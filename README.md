# Turnip-KSU-Build

Build repository for the Turnip (Mesa freedreno Vulkan) **Magisk / KernelSU**
module and its adrenotools variant.

The layout is deliberately small and modular:

| Path | Role |
|------|------|
| `module/` | module payload (zip root), shipped **verbatim** — real, reviewable, shellcheck-able scripts; `module.prop` version fields are stamped at pack time |
| `scripts/` | one file per build phase |
| `config.sh` | the only place paths and knobs live (environment-overridable) |
| `build.sh` | thin entry point |
| `turnip_workdir/` | download/cache slots (`Android-NDK/`, `mesa-source/`, `archives/`), staging, logs (gitignored) |
| `out/` | `turnip.zip`, `turnip_adrenotools.zip`, `update.json`, `SHA256SUMS`, `build-info.json` (gitignored) |

## Requirements

`meson ninja patchelf zip unzip curl git` are required on PATH
(`./build.sh deps` verifies them); `ccache flex bison glslang
glslangValidator pip` are recommended and only reported as warnings (meson
drops a missing ccache wrapper on its own).  The Python `mako` module is
installed automatically when missing.

## Quick start

```sh
./build.sh                 # all phases: deps -> mesa -> audit -> module -> adrenotools -> update-json
```

Artifacts land in `out/`.  `build.sh` never downloads anything twice: see
**Caching** below.

## Phases and flags

```sh
./build.sh [all|deps|mesa|audit|module|adrenotools|update-json|lint|clean|clean-all]
```

| Flag | Effect |
|------|--------|
| `--mesa-dir <dir>` | build an existing mesa tree; it is used untouched and **never fetched** |
| `--mesa-rev <rev>` | pin the mesa checkout to a revision (reproducible builds) |
| `--update-mesa` | refresh the cached checkout (clean tree required; full trees fast-forward, shallow trees are force-updated to the branch tip) |
| `--force-fetch` | re-download cached archives (NDK etc.) |
| `--hal <file>` | use a prebuilt `libvulkan_freedreno.so` (skips the mesa phase) |
| `--out <dir>` / `--workdir <dir>` | override output / cache directories |
| `-j, --jobs <n>` | ninja parallelism |

## Caching rules

Everything needed from the network lives under `turnip_workdir/` in
**version-agnostic slots** and is reused if present and verified:

* `Android-NDK.zip` (archive) → `Android-NDK/` (extracted tree): verified
  against the pinned `NDK_SHA256` from `config.sh` (the upstream `.sha1`
  sidecar is 404 for r30; with an empty pin the sidecar/zip-test fallback
  applies), plus a `unzip -t` test; the tree is re-unpacked only when the
  archive hash changes (`.unpacked` stamp).  Bumping `NDKVER` simply
  re-verifies and refreshes these slots in place; the mesa build dir is
  additionally recreated when the NDK toolchain version changes, because
  object files built by the previous clang cannot be reused (a dir without
  the recorded `.ndk-fingerprint` is recreated once).
* `mesa-source/`: the cached checkout, pulled with `git clone --depth=1`
  (shallow; set `MESA_CLONE_DEPTH=0` for a full clone); used as-is, only
  touched by `--update-mesa` or `--mesa-rev`.
  Reusing an existing checkout instead of cloning works by linking it into
  the slot — `ln -s ../../mesa-main turnip_workdir/mesa-source` — and the
  same trick applies to the NDK slot (`Android-NDK/`).
* Downloads go to `*.part` and are atomically renamed, so an interrupted
  fetch never leaves a half archive behind.

`SDKVER` defaults to API 29 (Android 10) and is only the ELF loader/ABI
floor: Mesa compiles the gralloc/metadata transports and newer-Android buffer
support unconditionally and selects the available transport at runtime, so
the same HAL covers Android 10 through current releases.

Meson cross/native files (`android-aarch64.txt`, `native.txt`) are generated
from `config.sh` (`SDKVER`, NDK directory), stashed under `turnip_workdir/`
and copied into the source tree **only while it is being configured and
compiled**; they are removed again afterwards so the mesa checkout stays
clean.  The copies keep their stashed mtimes, so unchanged files do not make
ninja re-run meson — steady-state builds go straight to ninja (sub-second
no-op).  The HAL is compiled with `-O3` and ThinLTO (Mesa only allows
`b_lto` through its `allow-broken-lto` override, which the build sets); the
build directory also records the Meson build flags (`.meson-build-flags`),
and changing the optimization level or LTO mode recreates it so object files
built with the previous flags are never reused.

`./build.sh clean` removes the staging directories and `out/`; `clean-all`
additionally removes every cache slot under `turnip_workdir/` (symlinked
source trees are never touched — only the links themselves are removed).

## Maintainer duties

* The module version is generated, not maintained by hand: pack phases read
  `$MESA_DIR/VERSION` and write `version` (verbatim) and `versionCode` (digits
  only) into the staged `module.prop`, exactly like `freedreno_turnip-CI`.
  Mesa `27.0.0-devel` therefore becomes `version=27.0.0-devel`,
  `versionCode=2700`.  Note the change in `changelog.md`; that is the only
  manual edit needed for a release.
* `out/update.json` uses the same Mesa-derived values and is cross-checked
  against the packed `module.prop`, so the zip and the update channel cannot
  disagree.  `out/build-info.json` reports both as well.
* Packing a prebuilt HAL without a Mesa tree (`--hal` with no `--mesa-dir`)
  requires explicit `MODULE_VERSION` and `MODULE_VERSION_CODE` values.
* The `mesa` source is abstracted in `config.sh` (`mesasrc`, `mesabranch`);
  it defaults to the maintained fork
  `https://github.com/LFRon/Turnip-Enhanced.git` (branch `main`).

## Releasing

Upload to the `github_run` release channel (the URL `module.prop` points at):

```sh
gh release upload github_run out/turnip.zip out/turnip_adrenotools.zip \
    out/update.json changelog.md --clobber
```

`update.json` references `RELEASE_BASE` from `config.sh`; adjust it if the
channel moves.

## Payload notes

`module/` is shipped verbatim (apart from the generated `version`/`versionCode`
lines in `module.prop`) and follows the KernelSU metamodule contract:

- The payload is the canonical `system/vendor/...` tree.  Every manager that
  mounts module files provides it through its standard path (a KernelSU
  metamodule mounts or injects it, Magisk magic-mounts it, KernelSU <= 2.x
  overlays `/system` and `/vendor` natively).  `skip_mount` is never set -- a
  stale marker from the removed v3 design is deleted at install time -- so no
  manager is ever told to skip the module.
- The single criterion that decides whether the boot scripts serve the HAL
  themselves is the dedicated attribute `KernelSU_Module=true` in
  `module.prop`.  `customize.sh` stamps it at install time (`true` only for a
  KernelSU install), so Magisk and every other manager keep mounting the
  canonical payload and never enter that path.
- On KernelSU the module always serves the HAL itself:
  * KernelSU >= 3 mounts no module files by itself (v3.3.1 `init_event.rs`
    executes only a metamodule's `metamount.sh`), so without a metamodule
    nothing else would supply the HAL at all;
  * `post-fs-data.sh` binds the payload over the stock HAL before the
    metamodule's mount stage (fixed KernelSU order: metamodule post-fs-data ->
    module scripts -> system.prop -> metamount.sh -> post-mount), so the bind
    sits below a metamodule mount.  The bind carries no `source=KSU` marker,
    and KernelSU's per-app "unmount modules" feature only detaches mounts in
    its own umount list (`metamodule.md` requires metamodules to mark their
    mounts `KSU`; `kernel/feature/kernel_umount.c` walks that list), so Turnip
    stays available even with "unmount modules by default" enabled;
  * `post-mount.sh` re-checks after the manager's mount stage and binds on top
    when the payload is still not live (no metamodule, a mount tree without
    this payload, or a manager mount that shadowed the earlier bind);
  * `turnip-provision.sh` is the shared helper (idempotent: nothing happens
    when the live HAL already is the payload; the payload is relabelled to
    `same_process_hal_file` first) and `uninstall.sh` detaches exactly those
    binds again.
  The bind source (`/data/adb/modules/<id>/...`) is visible in
  `/proc/*/mountinfo`; that is the deliberate price of a supply that survives
  KernelSU's per-app unmount policy.
- `action.sh` reports the attribute, the metamodule, whether the live HAL
  matches the payload, the mount type and how many module binds are attached,
  and tails `provision.log`.
