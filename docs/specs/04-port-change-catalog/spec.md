# 04 — Port Change Catalog

**Task:** Catalog every category of change made to the vendored source because of the Windows/MSVC
port, so those changes can be faithfully **replayed** on a newer upstream. Also define how to
regenerate the authoritative diffs from the baselines.

The changes fall into **7 categories**. Categories 1–2 are bulk but **mechanical** (redo by
re-vendoring / regenerating). Categories 3–6 are the **hand-maintained patch set** — small,
localized, and the real work of an upgrade. Category 7 is the build system.

---

## 1. Bundled dependency vendoring *(mechanical, largest surface)*

Upstream bison/m4 pull gnulib and (for bison) an external m4 via autotools. winflexbison instead
**checks in** the code:

- `common/misc/` — a gnulib subset + libbison support (bitset, obstack, hash, quotearg, argmatch,
  xalloc, timevar, mbswidth, `bitset/`, `glthread/`, …). Maps to **bison-side gnulib**
  (`upstream/gnulib` @ `7818455…`).
- `common/m4/` — a **complete bundled GNU m4** (`m4.c`, `builtin.c`, `eval.c`, …) with its own
  gnulib in `common/m4/lib/` — maps to **m4-side gnulib** (`upstream/gnulib` @ `3639c57…`). Exists
  because bison needs an m4 processor at runtime and it is linked in-process (see category 5).

**Replay:** re-vendor from the new baselines rather than merging line-by-line. Preserve the two
build exclusions (they mirror upstream's own build):
- `common/CMakeLists.txt` excludes `m4/lib/regexec.c`, `regcomp.c`, `regex_internal.c`,
  `malloc/dynarray-skeleton.c` — these are `#include`-d into other TUs (gnulib amalgamation);
  compiling them standalone double-defines symbols.

## 2. Generated files committed *(mechanical)*

Upstream produces these at build time; winflexbison commits them so no flex/bison/sh/m4 is needed
to bootstrap:

| Tool | Committed generated file | Generated from |
|---|---|---|
| Flex | `flex/src/scan.c` | `scan.l`, by `win_flex` itself (below) |
| Flex | `flex/src/parse.c`, `parse.h` | `parse.y` — taken from the flex release tarball |
| Flex | `flex/src/FlexLexer.h` | `FlexLexer.h.in` — taken from the release tarball (configure fills in the version) |
| Flex | `flex/src/cpp-flex.h`, `c99-flex.h`, `go-flex.h` | `<lang>-flex.skl` via `flex/mkskel.py` |
| Flex | `flex/src/flexlexer-flex.h` | `FlexLexer.h` via `flex/mkskel.py` |
| Bison | `bison/src/parse-gram.c`, `parse-gram.h` | `parse-gram.y` |
| Bison | `bison/src/scan-gram.c`, `scan-code.c`, `scan-skel.c` | the `.l` files |

**Replay:** regenerate from the new upstream (with a bootstrap flex/bison/m4), then re-apply any
in-generated-file port touches (e.g. the flex `--wincompat` emission lands inside `scan.c` and the
skeleton headers — those follow automatically once category 4 is in the skeleton source).

**Flex recipe** (as used for 2.7.16 and 2.7.17):

1. Take `parse.c`, `parse.h`, `scan.c` and `FlexLexer.h` from the release tarball
   (`gh release download vX.Y.Z -R westes/flex`, check `SHA256SUMS`). Its other `src/` files match
   the git tag; check that with `diff -r --strip-trailing-cr`.
2. **Skeleton headers:** `python flex/mkskel.py`. It does what upstream's `src/mkskel.sh` and the
   `flexlexer-flex.h` rule in `src/Makefile.am` do, without sh or sed, reads the version from
   `flex/src/config.h`, and feeds m4 LF copies of its inputs (a CRLF checkout would otherwise put
   `\r` inside the string literals). It needs GNU m4 (MSYS2's is found by default). Its output
   matched upstream's `mkskel.sh` byte for byte on the pristine 2.7.16 sources. Re-run it after any
   edit to a `.skl` file, `flexint_shared.h`, `tables_shared.h`, `tables_shared.c` or
   `FlexLexer.h` — win_flex reads the compiled-in headers, never the `.skl` files.
3. **`scan.c`:** the tarball's copy includes `<unistd.h>`, so build `win_flex` once with that line
   swapped for `<io.h>` by hand, then regenerate it with the port's own tool, the way upstream's
   stage-1 build does:
   `cd flex/src && win_flex --wincompat -o scan.c -t scan.l | tr -d '\r' > scan.c.new`, move it over
   `scan.c`, rebuild, and run it again — the second run must reproduce `scan.c` byte for byte.
   For 2.7.16 the result matched the tarball's `scan.c` except for the `--wincompat` block and the
   `#line` numbers it shifts.

**A small point release** (as for 2.7.16 → 2.7.17): merge `git -C upstream/flex diff <old> <new>
-- src` by hand, bump `config.h`, and still take `FlexLexer.h` from the tarball — it carries the
version too, and a stale one fails every C++ test with `FlexLexer.h version mismatch`. Then
`mkskel.py` and the `scan.c` step above.

**MSYS2 sed is fine.** An earlier note here said MSYS2's sed 4.9 corrupts `mkskel.sh`'s escaping
pass. It does not: running `mkskel.sh` from a script file gives correct output. The corruption came
from typing the command through a tool that collapses `\\` to `\`.

**Bison build note (do not "fix"):** `bison/CMakeLists.txt` excludes `scan-code.c`, `scan-gram.c`,
`scan-skel.c` from direct compilation because each is `#include`-d by a thin wrapper TU
(`scan-code-c.c`, `scan-gram-c.c`, `scan-skel-c.c`). This is intentional and mirrors upstream.

## 3. Hand-written MSVC `config.h` ×3 *(hand-maintained)*

Replace autoconf-generated config. **These are the primary porting artifacts.**

- `flex/src/config.h` — small: `PACKAGE`/`VERSION` strings, `HAVE_STDBOOL_H`, `HAVE_LIMITS_H`,
  `HAVE_LOCALE_H`, `HAVE_DECL___FUNC__`, and `strcasecmp` → `_stricmp`. Only what flex's sources
  test; `flex/CMakeLists.txt` defines `HAVE_CONFIG_H` so `flexdef.h` includes it. New with flex
  2.7.16, whose `version.h` takes `FLEX_VERSION` from `VERSION`; `mkskel.py` reads the version from
  here too, so **this is the one place the flex version is set**.

- `common/misc/config.h` — the big one. `#include <io.h>`; defines `STDIN/STDOUT/STDERR_FILENO`,
  `ssize_t`; stubs the entire gnulib `_GL_ATTRIBUTE_*` family, `_Static_assert`, `_Noreturn`,
  `_GL_INLINE`/`_GL_EXTERN_INLINE`, `S_ISDIR`, etc. (the keyword/attribute shims gnulib normally
  derives from autoconf).
- `bison/src/config.h` — `#pragma once`; version/package strings, `ssize_t`→`ptrdiff_t`,
  `RENAME_OPEN_FILE_WORKS`, an `fopen`→`_fsopen(…,_SH_DENYNO)` redirect (Windows share semantics),
  prototypes for `_stpcpy`, `strverscmp`, `obstack_printf` (provided by `common`).

**Replay:** carry these forward mostly as-is; reconcile against the new gnulib's `_GL_*` macro set
(new gnulib may add/rename attribute macros that need new stubs) and the new bison's `config.h.in`
feature list.

## 4. `unistd.h` avoidance (not shimming) *(hand-maintained)*

There is **no `unistd.h` shim file**. Two mechanisms instead:
- Build-time: `common/misc/config.h` pulls `<io.h>` and defines the `*_FILENO` macros.
- Emit-time: flex's `--wincompat` option makes **generated scanners** emit `<io.h>` +
  `#define isatty _isatty` / `#define fileno _fileno` instead of `<unistd.h>`. Documented in
  `winflexbison/UNISTD_ERROR.readme`. Wiring: `OPT_WIN_COMPAT` in `options.h`/`options.c`,
  `ctrl.win_compat` in `flexdef.h`, and in `main.c` the option case plus a
  `visible_define("M4_YY_WIN_COMPAT")` next to `M4_YY_NO_UNISTD_H`, and the help text. The output
  lives in `cpp-flex.skl` (the default C/C++ back end) and `c99-flex.skl` (`--emit=c99`; it had no
  way at all to leave `<unistd.h>` out). The Go back end is not covered.
- Also under `M4_YY_WIN_COMPAT`, in both skeletons: the C `yyread`'s `read()` path (fast and full
  scanners, `-f`/`-F`) calls `_read` with an `unsigned int` count instead of POSIX `read` with a
  `size_t` (C4996 + C4267 otherwise). Not a `#define read _read`: that would also rename the C++
  scanner's `yyin.read(...)`. Found by the flex 2.7.16 suite (`fast_nul`, `full_8bit`, …).

**Replay:** ensure the `M4_YY_WIN_COMPAT` blocks survive in both skeletons; re-run
`flex/mkskel.py` and regenerate `scan.c`.

## 5. In-process subprocess replacement *(hand-maintained — deepest logic rewrites)*

POSIX `fork`/`pipe`/`exec` pipelines don't exist on MSVC; both are replaced with temp-file /
in-process equivalents.

- **flex filter chain** — `flex/src/filter.c` and `main.c`. Upstream forks one process per filter
  and connects them with pipes. The port runs the same filters one after another in-process, each
  reading the previous one's output from a delete-on-close temp file (`mkstempFILE`). `struct
  filter` gains `in_file`/`out_file`, `filter_apply_chain` takes the two files, and
  `filter_create_ext` and upstream's fork/pipe body sit in `#if 0` blocks. `filter_tee_header`
  writes the header branch to its own temp file and runs the rest of the chain over it.
  `filter_m4_p` runs the bundled m4 (`main_m4`, the same one bison uses) in place of the external
  `m4 -P`. In `main.c`, `initialize_output_filters` builds the chain and points `stdout` at a temp
  file; `apply_output_filters`, called from `flexend` on success, runs the chain from that file into
  the output file (or the real stdout for `-t`). `check_options` only picks the output name, and
  the setjmp/`wait()` code in `flex_main` is in `#if 0`, with `FLEX_EXIT` defined as `exit()`. Every
  hunk carries a `winflexbison:` comment.
- **bison → m4** — `bison/src/output.c`. Upstream opens a bidirectional pipe to an external `m4`;
  winflexbison declares `main_m4(...)` (line **724**), writes the m4 program to a temp file
  (`pid_tempname("~m4_in_")`, line **817**), calls the **bundled** m4 in-process (line **840**),
  reads back a temp output file. `#include <spawn-pipe.h>` is commented out (line **30**).
- **exe/data location** — `common/misc/app_path.c` (`get_app_path()` via `GetModuleFileNameA`) and
  `relocatable.c` (`GetModuleFileName`) let bison find its `data/` skeletons next to the exe. The
  m4 entry point is renamed `main`→`main_m4` in `common/m4/m4.c` (line ~406) so it links into
  `win_bison.exe`.

**Replay:** these are the highest-risk merges — diff the new upstream `filter.c` / `output.c`
carefully; the surrounding upstream code often changes around the `#if 0` regions.

## 6. Small flex source edits *(hand-maintained — small)*

Flex only (bison proper has **zero** inline ifdefs). Each carries a `winflexbison:` comment, so
`grep -rn winflexbison: flex/src` lists them all:
- `flexdef.h` — `<io.h>` in place of `<unistd.h>`; `<sys/wait.h>` and `<strings.h>` dropped.
- `tables.c` — `htonl`/`htons` via `_byteswap_ulong`/`_byteswap_ushort` (no `<netinet/in.h>`).
- `misc.c` — flex's own `xstrdup` in `#if 0`; gnulib's from `winflexbison_common` is used, and
  two definitions clash at link time.
- `main.c` — `_setmode(_fileno(stdout/stderr), _O_BINARY)` when `WINFLEXBISON_BINARY_OUTPUT=Y`;
  output, header, tables and backing-up files opened `"wb"`; `program_name` is `basename2(argv[0])`,
  which drops the directory and finds C++ mode from a `+` before the extension (`win_flex+.exe`).
- `main.c`, `--version` — prints `program_name`, i.e. `win_flex.exe 2.7.17`. Flex 2.7 hard-codes
  `flex`/`flex++` there; CMake's `FindFLEX` finds the version after the executable's own name, so
  upstream's wording would break it.
- The pre-VS2015 `snprintf` → `_snprintf` define in `flexdef.h` is gone: VS2017 is the minimum.

**Replay:** these are self-contained; re-apply verbatim to the same functions in the new flex.

### 6a. Bison line-ending / binary I/O *(hand-maintained — upgrade-fragile)*

Bison has its own Windows binary-mode handling, **not** `#ifdef`-guarded, and history shows it is
easily lost when bison is re-vendored. Keep these on every upgrade:

- `bison/src/main.c` — stdout/stderr set to `_O_BINARY` **only when `WINFLEXBISON_BINARY_OUTPUT=Y`**
  (env-var gated, commit `be28ee7`; default stays text so console CRLF is unchanged).
- `bison/src/files.c` `xfopen` — **force binary for write/append modes** so generated output
  (parser `.c`/`.h`, `.output` report, `.dot` graph, skeleton output) is LF like upstream. Reads
  stay text so CRLF **input** grammars have their `\r` stripped (`scan-gram.c` reads via `xfopen
  "r"`). Centralized here (not per-call-site) *specifically* because the original per-file `"wb"`
  patches (`a32e862`, in `scan-skel.c`/`print.c`/`print-graph.c`) were **silently lost** in the
  3.8.2 re-vendor — a central chokepoint survives future re-vendors. On POSIX `text == binary`.
  A mode with `t` (MSVC's explicit text mode) is left alone, for the one caller below.
- `bison/src/fixits.c` `fixits_run` — `--update`/`--fixit` rewrites the **user's own grammar**,
  not generated output, so it keeps that file's line endings: `uses_crlf()` looks at the first
  line of the backup, and a CRLF grammar is written with `"wt"` (text mode, so each `\n` becomes
  CRLF again); an LF grammar still goes through the forced binary. Without this, the `xfopen`
  forcing above turned a CRLF grammar entirely LF. Test: `winflexbison.update_keeps_line_endings`.
- `bison/src/location.c` `caret_set_file` — open the quoted source file **binary** (`"rb"`), not
  text: the caret code smashes `\r\n` itself and relies on true `ftell`/`fseek` byte offsets; text
  mode desyncs them, producing garbled/empty caret source-line echoes.
- `common/m4/builtin.c` `m4_syscmd` — the port emulates bison's `b4_cat` (`syscmd([cat <<'_m4eof'
  …])`) since there is no shell; it must **strip the here-doc delimiter lines**, else `_m4eof`
  leaks into generated code and diagnostics. (This trimming had regressed in the m4 1.4.19 upgrade.)
- `bison/src/files.c` `xfopen` — map **`"/dev/null"` → `"NUL"`**. The MSVC CRT has no `/dev/null`,
  and `scan-skel.c` redirects skeleton output there whenever complaints have been issued
  (`xfopen (complaint_status ? "/dev/null" : *out_namep, "w")`). Without the mapping *every*
  diagnostic-producing run dies with `bison: /dev/null: cannot open` appended to its stderr —
  24 of the first 25 autotest failures traced to this one line. `compute_output_file_names` in the
  same file already performed the substitution for `--output`, so this was a gap, not a decision.

**Replay:** after re-vendoring bison, grep the new tree for `xfopen`, `_setmode`,
`caret_set_file`/`fopen (caret`, `cat <<`, `/dev/null`, and `uses_crlf`, and re-apply. The `tests/bison-autotest`
suite catches regressions of all of these (diagnostic caret tests, `%define`/skeleton error tests,
and any test comparing a generated file).

**Class of defect worth naming: `/dev/null` is not a writable file on this port.** It has bitten
twice — the `xfopen` entry above, and `tests/bison-autotest/run.sh`'s C++-standard probe, which
linked to `-o /dev/null` and therefore reported every `-std=` flag as unsupported, silently skipping
59 `glr2.cc` test groups. Both failed quietly rather than loudly. When a Windows-side tool "does
nothing" for no visible reason, check this first.

### 6b. Temp-file handling *(hand-maintained)*

Both tools replace the Unix `fork`+`pipe` filter/m4 machinery with real temp files in `%TEMP%`
(there is no `fork`; MSVC has no `fmemopen`, and `tmpfile()` writes to the drive root and fails
without admin). Keep:

- `common/misc/pid_tempname.c` — temp names include `_getpid()` so **concurrent** win_flex/win_bison
  invocations get unique names (the documented race the port fixes). The folder is whatever
  `_tempnam(NULL, …)` picks: `TMP`, and only `TMP` — `TEMP` is never read. With `TMP` unset or
  pointing at a missing folder, it falls back to the root of the current drive (`\`), which
  usually needs admin rights (checked with a probe, 2026-12-04). Windows sets `TMP` and `TEMP` to
  the same folder by default, so this only bites where `TMP` was removed. **`FLEX_TMP_DIR` does nothing**, despite the changelog
  entry that added it: its only implementation, `add_tmp_dir()` in the old `filter.c`, was never
  called, and the 2.7.16 replay dropped it.
- **Delete-on-close** (MSVC `"D"` fopen flag) for the intermediate temp files, so they are removed
  when the handle closes — including on crash/kill — with no manual tracking:
  `flex/src/filter.c` `mkstempFILE`, `flex/src/main.c` `flex_temp_out_main` (`freopen … "w+D"`),
  `bison/src/output.c` `m4_in`/`m4_out` (`"wb+D"`). Each is used only via its `FILE*` handle, never
  reopened by name, so delete-on-close is safe. The old explicit `unlinktemp()`/`_unlink` paths were
  dropped (they only ran on clean exit and leaked otherwise).
- `bison/src/fixits.c` — `--fixit` `remove(backup)` before `rename(input, backup)`: MSVC `rename`
  fails if the target exists (POSIX overwrites), so a re-run reported "cannot backup".

**Replay:** small, self-contained; grep the new trees for `mkstempFILE`, `pid_tempname`, `"wb+"`
around `m4_in`/`m4_out`, and `rename` in `fixits.c`. `tests/winflexbison` (parallel resistance)
guards the concurrency + no-leak behavior.

### 6c. Bison skeleton divergences (`bison/data/`) *(hand-maintained — upgrade-fragile)*

`bison/data/` is data, not code: it is copied next to the exe and read at run time, so upgrades
tend to replace it wholesale and a patch here disappears without a compiler ever noticing. Until
2.5.26 the tree was byte-identical to upstream apart from `m4sugar/`. Now one patch lives here:

- `bison/data/skeletons/c.m4`, `b4_sizes_types_define` — an `_MSC_VER` branch in the `YYPTRDIFF_T`
  width ladder (#95). Upstream's ladder asks for `__PTRDIFF_TYPE__` (GCC/Clang), then `PTRDIFF_MAX`
  (`<stdint.h>`, which the skeleton includes only when `__STDC_VERSION__ >= 199901`), then falls
  back to `long`. MSVC publishes neither, and reports `__STDC_VERSION__` only under `/std:c11` or
  later, so every generated parser landed on `long` — 32 bits on 64-bit Windows, where `ptrdiff_t`
  is 64 — and every x64 build warned C4244 on `YYPTRDIFF_T yysize = yyssp - yyss + 1`. The branch
  takes `ptrdiff_t` from `<stddef.h>` and picks the maximum by `_WIN64`.

  **Do not "simplify" this by including `<stdint.h>` for MSVC instead** — the obvious fix, and it
  breaks the flex+bison combination: a generated flex scanner defines `INT8_MIN`, `INT32_MAX` and
  friends itself, and MSVC's `<stdint.h>` redefines them unguarded, so C4005 kills any translation
  unit holding both. `tests/flex` `core_yylex_wrapper` catches it; that is how it was found.

**Replay:** after re-vendoring `bison/data/`, grep the new `c.m4` for `_MSC_VER` — one hit in
`b4_sizes_types_define` — and re-apply. `bison.ptrdiff_width` in the CTest suite fails (loudly, on
x64) if it is lost. This is also an upstreaming candidate (#106): upstream master still has the
unguarded ladder.

**Build-dependency note:** a skeleton edit does not rebuild `win_bison`, so nothing in the build
graph used to connect it to the parsers the tests generate — an incremental build after a skeleton
change quietly recompiled the previous run's output. `tests/CMakeLists.txt` now globs
`bison/data/*` into `WFB_BISON_SKELETONS` and every `win_bison` custom command lists it in
`DEPENDS`. A newly *added* skeleton file still needs a cmake re-run.

### 6d. Flex `LexerInput` `gcount()` cast *(retired with flex 2.7.16)*

Was a backport: `return (int)yyin.gcount();` in `yyFlexLexer::LexerInput` (#73, C4244 on x64).
Upstream made the same change in `b198864a` (2021), and flex 2.7.16's `cpp-flex.skl` has it, so
the port no longer carries anything here. `flex.cxx_batch_lexer_input` stays as the guard (it
regenerates `cxx_basic.ll` with `-B`, because the line is only in the non-interactive branch).

### 6e. Bison `lalr.c` trace format *(bug fix — send upstream)*

One line. Not a Windows workaround: it is wrong on any LLP64 target, upstream included.

- `bison/src/lalr.c:152` — `"goto_map[%d (%s)] = %zu .. %zu\n"` instead of `%ld .. %ld`.
  `goto_number` is `size_t` (`lalr.h:80`, same upstream). On LP64 Linux `%ld` and `size_t` are
  both 64-bit, so upstream never saw a problem. On MSVC x64 `long` is 32-bit, so `%ld` cuts each
  value down to 32 bits. MSVC reports it as C4477.

**How bad it is: not very.** Measured, not assumed. The MSVC x64 varargs slot is 8 bytes and
`%ld` consumes the whole slot, so the later arguments on the line are **not** shifted — only the
printed value itself is truncated. It takes a value above 2^32 to show, i.e. more than 4 billion
gotos. So this is a correctness fix and a C4477 fix, not a visible-bug fix.

**One visible difference from upstream.** `goto_map[i+1] - 1` underflows to `SIZE_MAX` when the
range is empty, which happens for the first nonterminal. `%ld` printed that as `-1`; `%zu` prints
`18446744073709551615`. Both show the same bits. Upstream on Linux still prints `-1`, so our trace
output differs there.

Only reached with `--trace=automaton`, so it affects developer trace output and nothing else.

**Replay:** after re-vendoring bison, check whether the line still says `%ld`. If upstream has
taken the fix, drop this entry. Nothing in the test suite covers it — the trace output is not
compared anywhere.

**Upstream:** worth reporting; the fix applies to any LLP64 target, not just this port. Mention
the `-1` → `SIZE_MAX` display change, since upstream may prefer to keep the old display.

### 6f. Bison `IGNORE_TYPE_LIMITS` MSVC arm *(fills a gap upstream left open)*

About six lines, in one file, at the place upstream built for it.

- `bison/src/system.h` — a new `# elif defined _MSC_VER` arm for
  `IGNORE_TYPE_LIMITS_BEGIN` / `_END`, using `__pragma (warning (push))` /
  `(disable : 4307 4308)` / `(pop)`.

Upstream wrote this macro pair to say "the code between these markers compares against type limits
on purpose". It has a GCC arm and an empty `#else`, so on MSVC the markers do nothing and the
`INT_ADD_WRAPV` / `INT_MULTIPLY_WRAPV` expansions inside them warn. Three files use the markers:
`InadequacyList.c:37`, `strversion.c:31`, `symtab.c:1082`. They produce C4307 ×2 and C4308 ×4.

Chosen over `/wd4307` on the whole `win_bison` target because it covers only the regions upstream
already marked. A new signed-overflow constant somewhere else in bison still gets reported. It
also keeps the `-DWFB_VENDOR_WARNINGS=ON` audit free of warnings upstream has already called
intentional.

**Replay:** after re-vendoring bison, check whether the `#else` is still empty. If upstream has
added an MSVC arm, drop this entry.

**Upstream:** worth offering as-is. It fills a branch upstream left open and changes nothing for
GCC or clang.

### 6g. Flex `flexint_shared.h` split *(retired with flex 2.7.16)*

Was a backport of upstream `5574881` (2018) and three follow-ups: a generated scanner now includes
only `flexint_shared.h` (the `flex_int*_t` typedefs), not all of `flexint.h`, whose limit macros
clashed with the SDK's `<stdint.h>` — C4005 ×9 in every C++ scanner MSVC compiled (#29). Flex
2.7.16 ships the split, so nothing is carried. `flex.flexint_h_stdint_cxx` stays as the guard;
`flex.flexint_h_stdint` (the C scanner) passes either way.

### 6h. Bison D skeleton fixes (`d.m4`, `lalr1.d`) *(backport — retires on the next bison upgrade)*

Two hunks, eight lines, taken byte for byte from upstream. Like 6d and 6g this is a **backport of
upstream fixes that postdate the vendored release** (3.8.2), not a Windows patch — the D backend is
broken the same way on every platform.

- `bison/data/skeletons/lalr1.d` — `%code lexer` wrapped the block in
  `private class YYLexer implements Lexer {`. `implements` is Java; D inherits with `:`. The class
  declaration does not parse, so nothing after it compiles either.
- `bison/data/skeletons/d.m4` — `SymbolKind.toString` took a template sink constrained by
  `isOutputRange` and wrote through `put()`. Both live in `std.range`, which the generated parser
  never imports (it imports `std.format` and `std.conv`). The replacement takes a plain
  `void delegate(const(char)[])` and writes with `formattedWrite`, which the existing imports cover.

The `d.m4` half only bites when something instantiates that template. `%define parse.error detailed`
does: the generated error builder calls `format()` on a `SymbolKind`.

**Upstream commits**, both in `akimd/bison`, both 2022-09-19:

| Commit | Issue | What |
|---|---|---|
| [`be45280`](https://github.com/akimd/bison/commit/be4528096ec05f0d58bd9ff53a293e1ec3193a85) | [#84](https://github.com/akimd/bison/issues/84) | `lalr1.d` interface syntax, plus a `tests/d.at` case |
| [`0faf371`](https://github.com/akimd/bison/commit/0faf3719926defc459c10b0a8d04d6a29c47a53f) | [#88](https://github.com/akimd/bison/issues/88) | `d.m4` `SymbolKind.toString` |

Checked against savannah (the GitHub mirror stops at 2022-09-20): these two, plus copyright bumps,
are the **complete** post-3.8.2 history of both files, so with them the D skeletons here match
current upstream. Nothing to offer upstream.

Why the port never picked it up: bison 3.8.2 was tagged 2021-09-11 and there has been no release
since, so every released bison still generates D that will not compile.

**Tests.** `tests/bison/cases/d_skeleton.y` carries both triggers (`%code lexer` and
`%define parse.error detailed`). Five content checks over the generated file run everywhere —
MSVC cannot compile D — and a sixth test compiles it for real when CMake finds `ldc2`, `ldmd2`,
`dmd` or `gdc` (AppVeyor installs LDC in one cell; see `.appveyor.yml`). All six fail if either
hunk is reverted. The vendored autotest copy `tests/bison-autotest/at/d.at` also carries upstream's
new case, but its D groups skip: `run.sh` sets `BISON_DC_WORKS=false`.

**Replay:** after re-vendoring bison, check whether upstream's `lalr1.d` already says
`private class YYLexer: Lexer`. Any bison newer than 3.8.2 will, and this entry can be dropped
whole — the tests stay and keep passing.

### 6i. Flex `inline` on the generated `yywrap` *(retired with flex 2.7.16)*

Was a one-word port fix (`b2d5968`, 2021, issue #70): with `%option c++ noyywrap` and
`--header-file`, flex wrote `int yyFlexLexer::yywrap() { return 1; }` into both the `.cc` and the
header, and a program that included the header failed to link (LNK2005); `inline` made the
duplicate legal. Flex 2.7.12 changed what `--header-file` means for C++ (upstream #483): the
header file now holds `FlexLexer.h` itself, and the stub is emitted by `cpp-flex.skl` into the `.cc`
only. So there is no duplicate to fix and the `inline` was not re-applied. `flex.cxx_noyywrap_header`
still links a second translation unit that includes the generated header, so a regression fails the
build.

### 6j. Bison grammar-as-untrusted-input hardening *(backport — retires on the next bison upgrade)*

A grammar file is attacker-controllable input (CI that runs bison over a downloaded or
pull-requested `.y`, a service that compiles user grammars). Two 3.8.2 CVEs let a grammar reach
outside the build; both are fixed by backporting upstream's own post-3.8.2 commits.

- **CVE-2026-56390** — `%output`/`%header` name an output path, so a grammar could write a file
  anywhere (`%header "../x.h"`). Backport of upstream `8d101c19`: a new `valid_output_file_name`
  rejects any name with a path separator, and the `%output` action and `handle_header` complain and
  ignore an invalid name. Lives in **`bison/src/parse-gram.y`** *and* its committed generated copy
  **`bison/src/parse-gram.c`** (the build does not run bison on itself, so both are hand-edited in
  lockstep — the `handle_header` prototype gained a `location const *`, and the `.c` passes
  `&(yylsp[0])`). **Port divergence from upstream:** upstream checks only `strchr(file, '/')`;
  this port rejects `/`, `\` and `:` (`strpbrk(file, "/\\:")`), because on Windows a backslash is
  also a separator and `C:` is drive-relative. In practice `/` is the only vector reachable through
  a bison grammar string anyway — a literal `\` is an escape introducer in those strings and is
  eaten before it reaches the name — but the extra two cost nothing and document intent.
- **CVE-2026-56389** — `%define tool.xsltproc` chose the program `--html` runs through `execvp`, so
  a grammar could run anything. Backport of upstream `3169c1e7`: **`bison/src/print-xml.c`**
  `print_html` hardcodes `"xsltproc"` (found on `PATH`) instead of reading the muscle, and
  **`bison/src/reader.c`** drops the `tool.xsltproc` default. The define is now inert.

**Replay:** after re-vendoring bison, grep the new tree for `valid_output_file_name` and
`tool.xsltproc`. If upstream has merged both (3.8.2 predates them), the vendored code already
carries the fix and the only port-specific part to re-apply is the `\`/`:` widening in
`valid_output_file_name`. `winflexbison.grammar_security` in the CTest suite exercises all three:
the traversal must be refused and write nothing, the `--html` tool must ignore the grammar's
sentinel, and a legitimate grammar must still build. It failed in both CVE directions before the
fix.

### 6k. gnulib `windows-spawn.c` fd probe *(fills a gap the port left open — re-apply on every gnulib re-vendor)*

`win_bison --html` starts `xsltproc` through gnulib's `execute()` → `spawnpvech()`. Before that,
`init_inheritable_handles()` in **`common/m4/lib/windows-spawn.c`** asks `_get_osfhandle()` about
every fd up to `_getmaxstdio()` (512). The CRT only has slots for the fds it has handed out (64 at
first), and for a higher fd the call is an "invalid parameter":

- **Release:** the default handler kills the process, exit `0xC0000409`. Shipped that way in
  2.5.25 and 2.5.26 — `--html` crashed whenever an `xsltproc` was on `PATH`.
- **Debug:** the CRT first shows an assert dialog (`osfinfo.cpp`, `fh < _nhandle`) and waits for a
  click. On CI nobody clicks, so the job hangs: that is how the clang-cl Debug job on GitHub
  Actions found it (its runner has an `xsltproc`; AppVeyor's does not, and neither do most dev
  boxes, which is why it stayed hidden).

Upstream has the same code, still unchanged on gnulib master as of 2026-12. Upstream avoids the
crash through gnulib's `msvc-nothrow` / `msvc-inval` modules (`GNULIB_MSVC_NOTHROW`,
`HAVE_MSVC_INVALID_PARAMETER_HANDLER`), which the port never vendored or configured. Turning them on
would not be enough anyway: the Debug CRT asserts *before* any invalid-parameter handler runs.

**The patch:** a `probe_osfhandle()` wrapper near the top of `windows-spawn.c`, under
`#if defined _MSC_VER && !GNULIB_MSVC_NOTHROW`. For the length of one call it sets a no-op
*thread-local* invalid-parameter handler and turns off `_CRT_ASSERT` reports, then puts both back.
The two `_get_osfhandle (fd)` calls in `init_inheritable_handles()` go through it. Nothing else in
the file changes. The other `_get_osfhandle` calls in `execute.c` are left alone: they only see
fds that are open (`NUL`, or 0–2).

Reach: only code that spawns a program — bison's `--html` and m4's `syscmd`/`esyscmd` (which
bison's skeletons do not use). Bison's own m4 runs in-process (category 5), not through this path.

**Replay:** after re-vendoring gnulib, check whether `init_inheritable_handles()` still probes up
to `_getmaxstdio()`. If it does, re-apply the wrapper. If the port ever starts building
`msvc-nothrow`, the `#if` steps aside for Release, but keep the `_CRT_ASSERT` part for Debug.
`winflexbison.grammar_security` is the safety net: it puts a fake `xsltproc`
(`tests/winflexbison/fake_xsltproc.c`, built into its own folder) first on `PATH`, so the spawn
always really happens. It then requires that the fake ran and that `win_bison` exited 0 or 1, not
a crash code, with a 60 s timeout so a Debug dialog fails the test instead of hanging the job.
Without the patch it fails both ways (Release: `0xC0000409`; Debug: timeout).

**Upstream:** not sent. It only matters for MSVC Debug builds upstream, since a configured gnulib
build gets `msvc-nothrow` for Release.

### 6l. Flex 2.7.16 MSVC / clang-cl fixes *(bug fixes — send upstream)*

Found while porting 2.7.16. None is Windows-specific in kind: they are LLP64 width mismatches,
non-standard C that GCC accepts, and plain slips. Each is marked `winflexbison:`.

In the **skeletons**, so they reach every user's generated scanner (found by the `/WX` test build):

- *Retired with flex 2.7.17:* `cpp-flex.skl`'s two `yyread` casts, `result = (int) n;` (C) and
  `LexerInput( (char *) buf, (int) max_size )` (C++), both C4267 on x64. Upstream made the same
  change in its `noyyread` fix (`8e966028`), so nothing is carried.
- `c99-flex.skl` — `const int YY_BUF_SIZE = 2 * YY_READ_BUF_SIZE;` at file scope is not C: a
  `const int` is not a constant expression. GCC and clang accept it as an extension; MSVC rejects
  it (C2099), so **no c99 scanner compiled with MSVC at all**. The port spells the value out under
  the same `#if BUFSIZ` test.
- `c99-flex.skl` — the same `result = (int) n;`; an unused local `i` in `yy_get_next_buffer`
  (C4101); and `/* ENDS special functions` was never closed, so it nested into the next comment
  (clang `-Wcomment`). `go-flex.skl` has the same unclosed comment; left alone, the Go back end is
  not built here.

Found later by the refreshed 2.7.16 test suite (`tests/flex`), all in code only some scanners get:

- `cpp-flex.skl`, `YY_DO_BEFORE_ACTION` with `%array` + `yymore()` —
  `yy_flex_strncpy(…, (int) (yy_cp - yy_bp) + 1)`. A pointer difference passed as `int` (C4244
  on x64).
- `c99-flex.skl`, `yymore()` — `yy_more_offset = (int) strlen(…)` (C4267 on x64).
- `c99-flex.skl`, debug output — `yy_act < (int) YY_NUM_RULES`. The c99 back end defines
  `YY_NUM_RULES` as a `const unsigned int`, so comparing it with the `int` `yy_act` is C4018.
- `c99-flex.skl`, `yy_switch_to_buffer` with `REJECT` — the state-buffer size check gets the
  same `(size_t)` cast upstream already has at its other two copies (C4018 on Win32 only).

In **flex's own sources** (the build must be warning-free for the AppVeyor gate):

- `gen.c` — `"footprint: %ld bytes"` printed a `size_t` (C4477; `long` is 32-bit on Windows): now
  `%zu`. Same class as bison's 6e.
- `gen.c` — `MAX(sz, (size_t) …)` compares an `int` with a `size_t`; on Win32, where both are 32
  bits, that is C4018. `sz` is cast.
- `main.c` — `visible_define_int(…, ctrl.bufsize)` passes a `size_t` to an `int` (C4267): cast.
- `filter.c` — unused local `cp` in `filter_fix_linedirs` (C4101): removed.
- `scan.l` — `int cclval;` is only used under `if (0 && …)`, so MSVC calls it unreferenced
  (C4101): initialised to 0. `scan.c` is regenerated from it (category 2).

**Replay:** after the next re-vendor, check each site; drop the ones upstream has fixed. The
`tests/flex` targets build under `/WX`, so a lost skeleton fix fails the build (the yymore ones in
`yymorearray*`, the debug one in `debug_c99`, the REJECT one in `reject_c99` on Win32); the source
fixes show up as warnings in the build log.

**Upstream:** none sent yet. The skeleton ones are the valuable part.

## 7. Build-system flags *(mechanical)*

In the CMake tree (see [../../../winflexbison/CMakeLists.txt](../../../winflexbison/CMakeLists.txt)):
- Root: needs CMake 3.16, with `CMP0091` and `CMP0092` set to `OLD` before `project()` so the
  MSVC flags keep their pre-3.15 form. Defines `-D_CRT_SECURE_NO_WARNINGS`,
  `-Dinline=__inline` (ucrt C-mode bug) and `-Drestrict=__restrict` (VS2017) — these two for **C
  only**, via `$<$<COMPILE_LANGUAGE:C>:…>`, which works only while no target holds both `.c` and
  `.cc` files. Also `__extension__=` (MSVC-only, not clang-cl), `-D_DEBUG` (Debug),
  `/utf-8` (both source **and** execution charset UTF-8 — the execution charset matters so bison's
  UTF-8 glyph literals, e.g. the item dot in `.output`/graphs, stay UTF-8 rather than being
  transcoded to the system codepage), optional `/MD`→`/MT` (`USE_STATIC_RUNTIME`).
- Subdirs: `-D_LIB` (common), `-D_CONSOLE` (both exes), link `kernel32.lib user32.lib`,
  `C_STANDARD 90` for common.

Additional keyword/attribute coping lives in `common/misc/config.h` (category 3), not the build
system.

---

## Regenerating the authoritative diffs

The diffs ARE the catalog's ground truth. Regenerate them from the baselines
([02](../02-baseline-mirrors/spec.md)) and store the artifacts in this folder
(`04-port-change-catalog/diffs/`) so an upgrade can see exactly what must survive.

```sh
# run from the workspace checkout, but NOT from inside a submodule --
# --show-toplevel would then resolve to the submodule instead of the workspace
ROOT=$(git rev-parse --show-toplevel)
OUT=$ROOT/docs/specs/04-port-change-catalog/diffs
mkdir -p "$OUT"

# Flex: vendored vs baseline (exclude committed generated files for the hand-patch view).
# Every flex hunk is also findable with: grep -rn "winflexbison:" winflexbison/flex/src
diff -ru --strip-trailing-cr "$ROOT/upstream/flex/src" "$ROOT/winflexbison/flex/src" \
     -x scan.c -x parse.c -x parse.h -x '*-flex.h' -x FlexLexer.h > "$OUT/flex-src.patch"

# Bison src: vendored vs baseline (exclude generated + the injected config.h)
diff -ru "$ROOT/upstream/bison/src" "$ROOT/winflexbison/bison/src" \
     -x 'parse-gram.*' -x 'scan-*.c' > "$OUT/bison-src.patch"

# Bison data: skeletons and m4sugar the exe reads at run time (category 6c)
diff -ru "$ROOT/upstream/bison/data" "$ROOT/winflexbison/bison/data" > "$OUT/bison-data.patch"

# M4: vendored vs baseline
diff -ru "$ROOT/upstream/m4/src" "$ROOT/winflexbison/common/m4" > "$OUT/m4-src.patch"

# gnulib (bison-side → common/misc): checkout the bison-pin first
git -C "$ROOT/upstream/gnulib" checkout 7818455627c5e54813ac89924b8b67d0bc869146
diff -ru "$ROOT/upstream/gnulib/lib" "$ROOT/winflexbison/common/misc" > "$OUT/gnulib-misc.patch"

# gnulib (m4-side → common/m4/lib): switch to the m4-pin
git -C "$ROOT/upstream/gnulib" checkout 3639c57a970191e0bf7a9789bd1341786d0255a1
diff -ru "$ROOT/upstream/gnulib/lib" "$ROOT/winflexbison/common/m4/lib" > "$OUT/gnulib-m4lib.patch"
```

> Path caveats: the vendored trees are re-organized relative to upstream (e.g. bison's `lib/`
> gnulib is split into `common/misc`; m4's gnulib is under `common/m4/lib`). The `diff` roots above
> are approximate — expect "only in" noise from the reorg and from vendored files that were dropped.
> The **signal** is the per-file hunks in the hand-maintained files (categories 3–6): `filter.c`,
> `output.c`, `flexdef.h`, `tables.c`, `main.c`, the skeletons (`cpp-flex.skl`, `c99-flex.skl`),
> the three `config.h`, `app_path.c`, `relocatable.c`, `m4.c`, `windows-spawn.c` (6k). Focus the
> review there.

Regenerating these diffs (against the OLD baseline) at the start of an upgrade confirms the catalog
above still matches reality before you touch anything.
