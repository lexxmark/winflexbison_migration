# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This working directory (`winflexbison_migration/`) contains the project plus supporting material:

- `winflexbison/` — the actual project: a Windows port of Flex and Bison
  (`lexxmark/winflexbison` on GitHub). This is where almost all work happens.
- `upstream/` — pristine upstream **baseline mirrors**, each checked out at the exact tag matching the
  currently vendored version, used for diffing when porting/upgrading: `upstream/flex` (@ `v2.7.16`,
  full history, so the old `v2.6.4` baseline is a tag away; the 2.7.16 port is on branch `flex-2.7.16`),
  `upstream/bison` (@ `v3.8.2`, from `akimd/bison`, carries the test suite), `upstream/m4` (@ `v1.4.19`),
  `upstream/gnulib` (at the commit pinned by bison's/m4's submodule). Not built, not committed to the
  project. See `docs/specs/02-baseline-mirrors/spec.md`.
- `docs/specs/` — the **upgrade playbook**: a repeatable process for adopting new upstream
  flex/bison/m4 releases (version inventory, baselines, test adoption, the Windows port-change
  catalog, upgrade runbook, validation gate). Start at `docs/specs/README.md`.

Unless told otherwise, assume any task refers to `winflexbison/`. When diffing against
upstream, use `upstream/<component>` as the baseline — not a fresh `master` checkout, which is newer
than the vendored version.

## Build

Requires Visual Studio 2017+ and CMake. Only MSVC (and clang-cl) toolchains are officially
supported (the root `CMakeLists.txt` warns if `MSVC` is not set).

Quick build via provided batch scripts (from `winflexbison/`), each configures with
the matching VS generator, builds Release, and produces a `cpack` zip package:

```
buildVS2017.bat
buildVS2019.bat
buildVS2022.bat
```

Equivalent manual invocation:

```
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
cmake --build build --target package   # produces build/win_flex_bison*.zip
```

CMake presets (`CMakePresets.json`) are also available for Ninja-based builds:
`x64-Release`, `x64-RelWithDebInfo`, `x64-Debug` (binaries land under `CMakeBuild/`).

Useful CMake options:
- `USE_STATIC_RUNTIME=ON` — link the static CRT (`/MT`) instead of the dynamic CRT (`/MD`); used
  by CI.
- `CPACK_PACKAGE_VERSION` — overrides the package version string embedded in the zip name.

Built executables always land in `bin/Release/win_flex.exe` and `bin/Release/win_bison.exe`
(hardcoded in the root `CMakeLists.txt` via `CMAKE_RUNTIME_OUTPUT_DIRECTORY_RELEASE`), regardless
of which build tree (`CMakeBuildVS2022/`, `CMakeBuild/build/<preset>/`, etc.) produced them; only
intermediate build files and the packaged zip live under the build tree itself.

`bin/Release/` must stay free of anything that isn't shipped: CPack does
`install(DIRECTORY "${CMAKE_RUNTIME_OUTPUT_DIRECTORY_RELEASE}/" DESTINATION "./")`, so every file
sitting there goes into the release zip — including artifacts left over from earlier builds.
Test executables are therefore redirected to `<build tree>/tests/bin/` by `tests/CMakeLists.txt`;
any new target that isn't part of the product needs the same treatment.

CI mirrors these paths: AppVeyor (`.appveyor.yml`) builds VS2022 and VS2019, each
Release+Debug × x64+Win32 (8 build jobs), plus two `WFB_JOB=autotest` jobs that run the bison
GNU Autotest instead of building the matrix cell (10 jobs total) — `matrix.exclude` keeps them to
VS2022/x64/Release, and `matrix.allow_failures` makes them non-gating, so they go red against a
green build rather than hiding the exit code. The suite is split across those two jobs by group
range (`WFB_AT_RANGE`, `-490` and `491-`) because all 776 groups in one job hit AppVeyor's
60-minute per-job wall; each half runs ~35 min including setup. GitHub Actions (`.github/workflows/os_windows.yaml`) builds with `clang-cl`
via Ninja, using the clang-cl that ships with the runner's Visual Studio (found via `vswhere`), not
a pinned LLVM: MSVC's C++ headers reject a clang older than they expect (STL1000), which broke the
job when it pinned LLVM 21. AppVeyor runs the CTest gate in **every build cell** (~19s each; the
test executables are built there anyway) and skips it in the autotest job; packaging happens in
`after_test` — also skipped in the autotest job — so a failing test produces no zip. GitHub
Actions runs the same CTest gate after its build, then packages.

The build is warning-free and two things keep it that way. The test targets compile with `/WX`
(set at directory scope in `tests/CMakeLists.txt`, behind `WFB_TESTS_WERROR`, default ON), so a
generated scanner or parser that starts warning fails the build at once — that is the class of
bug #73, #95 and #29 all were. The vendored targets deliberately do **not** get `/WX`, because a
newer MSVC or a re-vendor would then break the build on upgrade day; they are covered instead by
an AppVeyor step that captures the build log and fails the cell if it holds any warning line. To
land an upgrade before its warnings are dealt with, comment out that `findstr` line and/or
configure with `-DWFB_TESTS_WERROR=OFF`. See `docs/build-warnings-plan.md`.

VS2026 is not in the matrix: the worker image exists and ships MSBuild 18.7.8, but its CMake
(4.1.2) has no `Visual Studio 18 2026` generator, so those jobs fail at configure.

## Testing

The project has a CTest suite (wired via `enable_testing()` + `add_subdirectory(tests)` for
top-level builds) plus an opt-in MSYS2-driven bison autotest. See
`docs/specs/03-test-adoption/spec.md` for the full design.

- **Windows CTest gate — `runtests.bat`** (configure + build Release + `ctest`), no MSYS2 needed:
  - `tests/flex/` — the flex 2.7.16 suite adapted to CTest (275 exit-code tests; scanners
    generated with `win_flex --wincompat`, compiled with MSVC, run). Most are upstream's `*.rules`
    tests, which need m4 to expand: `tests/flex/generate.sh` (MSYS2) writes them into
    `tests/flex/ruleset/`, committed, so re-run it after refreshing `cases/*.rules`. 8 upstream
    shell-script tests (`tests/flex/scripts/`) are added when MSYS2's bash is found.
  - `tests/bison/` — a self-contained compile-run parser plus golden-diff diagnostics (win_bison vs
    golden captured from the reference bison; regenerate with `tests/bison/generate.sh` under MSYS2,
    whose `bison` package is 3.8.2, matching the vendored version).
  - `tests/winflexbison/` — **our own** port-specific tests (e.g. parallel-invocation resistance,
    verifying per-process temp files don't collide and don't leak).
- **Full bison GNU Autotest — `tests/bison-autotest/`** (776 groups), a POSIX-shell harness run
  under **MSYS2** against `win_bison.exe`: `runtests.bat --with-autotest`, or as a ctest test with
  `cmake -DWFB_MSYS2_AUTOTEST=ON`. Install its deps once with
  `tests/bison-autotest/install-msys2-deps.sh`.

MSYS2 runs `win_bison.exe` as an ordinary child process, so nothing needs env-var forwarding or
path translation. One trap: autotest splits `$PATH` on `:`, so a Windows-style entry
(`C:\msys64\...`) tears in half and hides every program in it. Set `PATH` in cmd before launching
bash, or use `/c/...` form inside it.

The upstream test sources live in the baselines under `upstream/`; the adapted copies are vendored
under `tests/`.

## Architecture

The CMake project is split into three subdirectories, each its own CMake project rolled into the
top-level build via `add_subdirectory`:

- **`common/`** (`winflexbison_common` static lib) — the portability layer shared by both tools.
  Built as C90. Contains:
  - `misc/` — bitset (`misc/bitset`) and gnulib thread helpers (`misc/glthread`) used by bison.
  - `m4/` — a trimmed-down vendored copy of gnulib (`m4/lib`), providing POSIX/gnulib functions
    (regex, malloc wrappers, etc.) that Windows/MSVC lacks natively. A few files are deliberately
    excluded from the build (`regexec.c`, `regcomp.c`, `regex_internal.c`,
    `dynarray-skeleton.c`) because flex/bison's own vendored regex sources are used instead.
  Both `flex/` and `bison/` link against this library.

- **`flex/`** (`win_flex.exe`) — vendored, Windows-patched copy of Flex's `src/`. Builds the main
  scanner-generator executable, excluding `libmain.c`/`libyywrap.c` from the exe (those instead
  form the separate `fl` static library, mirroring upstream Flex's `libfl`). Every port change is
  marked with a `winflexbison:` comment. The version lives in the hand-written `flex/src/config.h`.
  win_flex reads its skeletons from the generated `*-flex.h` headers, not the `.skl` files: after
  editing a `.skl`, run `python flex/mkskel.py` (needs MSYS2's m4). `scan.c` is regenerated by
  win_flex itself; see category 2 of `docs/specs/04-port-change-catalog/spec.md`.

- **`bison/`** (`win_bison.exe`) — vendored, Windows-patched copy of Bison's `src/` plus
  `bison/data/` (the skeleton/output templates Bison reads at runtime — copied next to the built
  exe via a post-build step) and `bison/lib/` (built into the `y` static library, mirroring
  upstream Bison's `liby`). Excludes generated scanner/parser/skeleton-compiler sources
  (`scan-code.c`, `scan-gram.c`, `scan-skel.c`) since those would normally be produced by
  flex/bison themselves during upstream's own build.

When porting a fix from upstream Flex or Bison, the counterpart source usually lives at the same
relative path under `flex/src/` or `bison/src/` — diff against the version-matched baseline in
`upstream/flex` or `upstream/bison` (see `docs/specs/04-port-change-catalog/spec.md` for the diff recipes)
to see what changed.

Two other top-level pieces are not part of the compiled product:
- **`custom_build_rules/`** — MSBuild custom-build-rule triplets (`.props`/`.targets`/`.xml`) that
  *consumers* of win_flex_bison install into their own Visual Studio projects to auto-invoke
  win_flex/win_bison on `.l`/`.y` files. See `custom_build_rules/README.md`.
- **`chocolatey/`** — Chocolatey package definition for distributing releases.

## Versioning

The project version is set once, in the `project(winflexbison VERSION x.y.z ...)` call in the
root `CMakeLists.txt`. Bump it there and add a matching entry at the top of `changelog.md` when
cutting a release. Per `README.md`: 2.4.x package versions bundle Bison 2.7, 2.5.x bundle Bison
3.x.

## Issues

Fixed issues are labelled `done` and left **open**; they are closed only once the release carrying
the fix ships. So an open `done` issue means "fixed on `dev`, not yet released" — don't close it
early, and don't read it as still-outstanding work.

## Committing

**Never run `git commit` or `git push` unless explicitly told to.** Make the edits, then stop and
report what changed and what the commit would say; wait for "commit this" / "push". This covers
the parent repo's submodule-pointer bumps as well as `winflexbison/` itself.

Commit messages: keep them short — a concise summary line, and at most a couple of body lines
only when the *why* isn't obvious. Don't restate the diff or write long explanations.
