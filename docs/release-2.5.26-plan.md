# Release Plan — win_flex_bison 2.5.26

## Purpose

Everything queued for the next release of `lexxmark/winflexbison`, plus the open decisions that
gate cutting it. Sections A and B are inventory (already done, needs no debate); sections C and D
are the decisions; section E is the mechanical checklist once C and D are settled.

Status of this document: **draft for review**. Nothing here is implemented beyond what is already
on `dev`.

## Snapshot

| | |
|---|---|
| Branch | `dev` (local and `origin/dev` both at `6cdfc60` before the E.1–E.3 edits) |
| Version | E.1–E.3 done in the working tree on 2026-11-27, not committed yet: `2.5.26` in the root `CMakeLists.txt`, changelog heading `### version 2.5.26` |
| Last release | v2.5.25, tagged 2022-01 |
| Last CI | AppVeyor build 1.0.190 (`6cdfc60`, 2026-10-26) — green on all 10 jobs; autotest 715 run, 703 pass, 12 fail (all on the xfail list), 61 skipped; GitHub Actions (clang-cl) green |
| Open on GitHub | 18 issues, 5 pull requests |
| Generated | 2026-08-18, refreshed 2026-10-25 and 2026-11-27 |

---

## A. Already in the box

The `### unreleased` section of `changelog.md` currently holds 20 entries. Grouped by what they
mean to a user:

### Correctness fixes

- win_bison not finding its `data/` directory when started through a symbolic link, e.g. the
  links winget creates in its `Links` folder (#97, fixed in `afb22e2`)
- random failures when several win_flex/win_bison run concurrently, as ninja/meson builds do —
  same `%TEMP%` names, mutual truncation, surfacing as `ERROR: end of file in string`, a crash,
  or silently wrong output (#86, #100; fix by @jonnysoe in #91)
- garbled or blank source lines in win_bison caret diagnostics
- stray `_m4eof` delimiter lines leaking into generated code and skeleton-emitted diagnostics
- `bison: /dev/null: cannot open` appended to stderr by every run that issued a diagnostic
- `--update`/`--fixit` failing with "cannot backup: Permission denied" when the rewritten
  grammar also produced a caret diagnostic
- win_flex/win_bison temp files are now delete-on-close, so they no longer leak when the tool
  crashes or is killed

### Warnings in generated output — fixed since this plan was written

These three are the ones a downstream user sees in their own build, not ours:

- generated parsers used a 32-bit `YYPTRDIFF_T` on x64, so every 64-bit build warned C4244 on the
  parser stack size (#95)
- every generated C++ scanner redefined nine limit macros that `<iostream>` also defines, giving
  9 × C4005 per scanner under MSVC (#29)
- `yyFlexLexer::LexerInput` returned `gcount()` (a `std::streamsize`) as `int`, warning C4244 on
  every x64 build of a non-interactive scanner (#73)

### Security fixes — belong in the release notes with their CVE numbers

Two bison CVEs against 3.8.2, both fixed by backporting upstream's own post-3.8.2 commits
(2026-10-25, on `dev`). A grammar file is untrusted input in CI and in any service that compiles
user grammars, so these matter to downstream consumers, not just us.

- **CVE-2026-56390** (path traversal): `%output`/`%header` could name any path, so a grammar could
  write a file outside the output directory. Now rejected. Upstream `8d101c19`, widened for Windows
  separators.
- **CVE-2026-56389** (program execution via `--html`): `%define tool.xsltproc` chose the program
  bison runs for the XML→HTML step. Removed; `xsltproc` is always taken from `PATH`. Upstream
  `3169c1e7`.

Catalogued as 6j. Covered by `winflexbison.grammar_security`, which failed in both directions
before the fix. Not fixed: flex's `outfile=`/`header-file=` can likewise point outside the dir, but
that mirrors flex's own `-o` and upstream flex has no such restriction — left as a documented
residual, not a divergence.

### Behavior change — needs its own callout in the release notes

- **win_bison now writes LF, not CRLF**, in generated parsers, headers, `.output` reports and
  `.dot` graphs — restoring the behavior 2.5.16 documented and 2.5.17 silently lost.

This is the one item in the set that can surprise a downstream consumer. It should not be a
bullet buried among twelve others — it belongs at the top of the release notes, stated plainly,
so anyone diffing generated output against a 2.5.25 baseline knows why every line moved.

**The wording matters, and the first draft of it was wrong.** This is not a new policy: it is a
repair. See section F for the verified history and the follow-ups it turned up.

### Build and test infrastructure

- fixed Debug builds with `USE_STATIC_RUNTIME=ON` failing to link, and C++ sources being built
  against the wrong CRT
- build with `/utf-8` so UTF-8 literals survive the MSVC execution charset
- added a CTest suite — the flex 2.6.4 suite, bison compile-run and golden-diagnostic tests, and
  port-specific tests — plus `runtests.bat`; run as a gate on AppVeyor
- added the full bison GNU Autotest (776 groups) as an opt-in harness run under MSYS2
- the build is at zero MSVC warnings on both x64 and Win32, and two things hold it there: `/WX` on
  the test targets (`-DWFB_TESTS_WERROR=OFF` to lift) and an AppVeyor step that fails a cell whose
  build log holds any warning line. Vendored warnings are suppressed per target rather than fixed;
  `-DWFB_VENDOR_WARNINGS=ON` brings them back for an audit. See `docs/build-warnings-plan.md` —
  that plan is complete
- CMake 3.16 is now the minimum (was 3.10); `flex.skl` is again the true source of `skel.c`, so
  regenerating the skeleton no longer drops `--wincompat`; `--trace=automaton` prints `goto_map`
  values with `%zu`

---

## B. Issues the release closes for free

No new work; verify and close as part of the release.

| Issue | Title | Why it closes |
|---|---|---|
| #97 | winget symlink / `data` not found | Fixed in `afb22e2`. Explanation already posted. |
| #100 | `extern_stdin:40: ERROR: end of file in string` | No code change was ever needed — #91 fixed it in `master` in 2023-03 and it has simply never been released (v2.5.25 is from 2022-01). Explanation already posted. |
| #17 | re-add bison + flex tests | This is exactly what the CTest suite and the MSYS2 autotest deliver. Open since 2018; @GitMensch's original ask. Worth calling out in the release notes rather than closing quietly. |
| ~~#6~~ | Make flex-lib and bison-lib projects | **Does not close — removed from this list 2026-11-27.** The thread asks for flex and bison *themselves* as libraries (a Conan request), not for `libfl`/`liby`; the owner called it not worth doing. (`fl.lib`/`y.lib` are not in the zip either.) Left open as is. |

Both #97 and #100 are still marked OPEN on GitHub despite having their closing comments posted.

---

## C. Candidates to fix before cutting — decision needed on each

### Recommended in

All five are now done, and #70 turned out to need no fix at all — it shipped in v2.5.25 and only
lacked a regression test, which it now has. Nothing in this section is still open.

| Issue | What | Notes |
|---|---|---|
| #95 | `YYPTRDIFF_T` not 64-bit compatible | **DONE (2026-08-23), on `dev` in `94ea54d`.** `_MSC_VER` branch in `b4_sizes_types_define` taking `ptrdiff_t` from `<stddef.h>`, maximum by `_WIN64`. Reproduced (C4244 at x64 in C and C++ mode, clean under `/std:c11`) and verified both directions through the harness: `bison.ptrdiff_width` is the only failing test on the pre-fix skeleton. First divergence in `bison/data/` — catalogued as 6c in `docs/specs/04-port-change-catalog/`, and an upstreaming candidate for #106 (upstream master still has the unguarded ladder). Do **not** re-do it by including `<stdint.h>`: that redefines the integer limits a generated flex scanner declares, and C4005 kills any TU holding both. |
| #73 | C4244 in `LexerInput` | **DONE (2026-08-24), on `dev` in `77978ed`.** `return (int)yyin.gcount();` — the same one-line cast upstream flex made in `b198864a` (2021-06-22), so a future flex re-vendor keeps it. Lives in the *skeleton*, not `FlexLexer.h`: `flex/src/flex.skl:1533` plus its compiled-in copy `flex/src/skel.c:1974`, which is the one win_flex actually reads. Only the non-interactive branch of `LexerInput` has the line and flex generates interactive scanners by default, so the test `flex.cxx_batch_lexer_input` regenerates `cxx_basic.ll` with `-B` and compiles it with `/we4244`; verified failing pre-fix. Catalogued as 6d. |
| #29 | 9 × C4005 in every generated C++ scanner | **DONE (2026-09-06), on `dev` in `1d46677`.** Closed upstream in the tracker but never actually fixed here. Backported upstream master's split: new `flex/src/flexint_shared.h` holds the `flex_int*_t` typedefs, `flexint.h` keeps only the limit macros, `flex.skl` includes the shared header, `skel.c` regenerated. Test `flex.flexint_h_stdint_cxx`; catalogued as 6g. The pre-existing `flex.flexint_h_stdint` never covered C++, which is why this survived. |
| #96 | Typo in repo metadata | **DONE (2026-09-08), fixed and closed on GitHub.** Not a code change. |
| #89 | D skeletons generate code that does not compile | **DONE (2026-09-11), on `dev`.** Backport of upstream's two post-3.8.2 fixes, eight lines across `bison/data/skeletons/lalr1.d` (`%code lexer` wrote Java's `implements`) and `d.m4` (`SymbolKind.toString` used `std.range` names the output never imports; reached via `%define parse.error detailed`). Verified with LDC both ways: the pre-fix skeletons fail to compile, the fixed ones compile, link and run. Six tests over `tests/bison/cases/d_skeleton.y` — five content checks that need no D compiler, plus a real compile when one is present (AppVeyor installs LDC in the VS2022/x64/Release cell). Catalogued as 6h. Croydon asked to close this as out of scope; taken anyway because it is upstream's own fix, retires itself on the next bison upgrade, and there has been no bison release in five years. |

### Needs discussion

| Issue | What | Notes |
|---|---|---|
| #70 | `%option c++` + `%option noyywrap` linker error (multiple definition) | **NOT A 2.5.26 CANDIDATE — already fixed and shipped.** `b2d5968` (2021-01-07) made `flex/src/main.c` emit `inline int yyFlexLexer::yywrap()`; it is in `master` and in the **v2.5.25** tag. The earlier triage here was wrong on two counts: it never checked whether the fix had landed, and it guessed at the `fl` library split, which is not involved — the bug is that flex writes its prolog once per output stream, so `header=` gets a second copy of the definition. Reproduced both directions on 2026-09-16 with the reporter's own test case (MSVC 2022): links clean as shipped, `LNK2005` with the `inline` removed. What was actually missing was a **test** — one word in a string literal, unprotected for five years. Now covered by `flex.cxx_noyywrap_header` (links a generated scanner against a second TU that includes the generated header; the assertion is the link step) and catalogued as 6i. Remaining work is bookkeeping: comment and close the issue, and decide whether to offer it to [westes/flex#472](https://github.com/westes/flex/issues/472). |
| #43 / #93 | Packaging: `find_package(FLEX)` cannot locate `FlexLexer.h` because the Chocolatey shim puts the exe elsewhere | A packaging fix, and a release is the natural moment for it. #93 (Chocolatey still on 2.5.25) is release mechanics regardless — see E.7. |

### Recommended out — post-release or upstream

| Issue | What | Why not now |
|---|---|---|
| #90 | `api.prefix{…}` breaks `yyerror()` | Upstream bison semantics, not a Windows port bug. Route to #106. |
| #47 | Colored output via textstyle | A feature, and a new dependency. |
| #72, #78, #69, #32, #34 | Support and documentation threads | Some are probably closeable with an answer rather than a change. Worth a sweep, but not a release blocker. |
| #16 | Restructuring the repo | Meta, open-ended. |

---

## D. Open pull requests — each needs a verdict

**Decided 2026-11-27: none of these is touched for 2.5.26.** Anything that is not part of the
release is left exactly as it is — no merge, no close, no comment. Same for #6 and #43. The
verdicts below stay as notes for later. For #71, note that flex 2.6.17/2.7.8 no longer have the
`buf_linedir` code it patches, so the flex upgrade (#110) replaces it.

| PR | Author | Size | What | Suggested verdict |
|---|---|---|---|---|
| #108 | @Croydon | +1/-1 | README status badge for the default branch | Check first: `a746398` on `dev` already retargeted the badge at the current AppVeyor project, so this may be superseded. Merge or close with the explanation. |
| #99 | @Febbe | +40/-47 | Further CMake cleanup | Needs review against the CMake work already on `dev`; conflicts likely. |
| #92 | @jonnysoe | +123/-1 | VS Code support | A feature. In or out? |
| #71 | @dpasukhi | +5/-5 | Empty lines with flex `-L` under GCC/Clang | Small, probably mergeable. |
| #59 | @KOLANICH | +17/-6 | MinGW-w64 compatibility | The project is MSVC-only by charter (the root `CMakeLists.txt` warns when `MSVC` is unset). Decline with a reason, or park behind an explicit "unsupported toolchain" note. |

---

## E. Release mechanics

Ordered; each step depends on the one before it.

1. ~~Bump `project(winflexbison VERSION 2.5.26 …)` in the root `CMakeLists.txt`.~~ Done 2026-11-27.
2. ~~Change `### unreleased` to `### version 2.5.26` in `changelog.md`, and reorder so the LF
   behavior change leads, followed by the correctness fixes, then the build/test work.~~ Done
   2026-11-27: LF first, then the two CVEs, then fixes, then build/test (already in that order).
3. ~~README pass — version references, badge, and the licensing wording from section G.~~ Done
   2026-11-27. The licence wording was already in (`baeb486`) and the badges already point at the
   kept AppVeyor project. Fixed the autotest table (passing was 694, really 703: 715 run − 12 xfail)
   and wrote "CMake 3.16 or newer".
4. ~~Green AppVeyor run on `dev` with the final content (ctest gate plus the autotest job).~~ Done
   2026-11-27: build 1.0.191 on `a750afa`, all 10 jobs green.
5. ~~Merge `dev` into `master`; tag `v2.5.26`.~~ Done 2026-11-27: `master` fast-forwarded to
   `a750afa`, lightweight tag `v2.5.26` (like the earlier tags), both pushed.
6. Done 2026-11-27: https://github.com/lexxmark/winflexbison/releases/tag/v2.5.26, one asset
   `win_flex_bison-2.5.26.zip` (Win32/Release, static CRT; sha256
   `d6b348e63ef2a1101298ace92f70db4ce917af9ac85afd4e822bea9aa7f9e18a`). Original step:
   GitHub release. v2.5.25 had **one** asset, `win_flex_bison-2.5.25.zip`, holding **Win32
   (x86) exes with the static CRT** (checked 2026-11-27), and the release body was the changelog
   section. Do the same: take the zip from the **VS2022 / Win32 / Release** AppVeyor cell (CI
   configures with `USE_STATIC_RUNTIME=ON`) and rename it to `win_flex_bison-2.5.26.zip`. A tag
   build names every cell's zip `win_flex_bison-v2.5.26.zip`, with a `v` and eight different
   builds under one name, so do not upload those as they are. The `win_flex_bison-latest.zip`
   convention is from the SourceForge days; v2.5.25 had no such asset, so nothing to keep.
7. Chocolatey part done 2026-11-27: `winflexbison3` 2.5.26.20261127 pushed, waiting on moderation.
   The nuspec's `<license>` became `<licenseUrl>` (Chocolatey 2.x rejects `<license>`). The winget
   manifest (`WinFlexBison.win_flex_bison`, added by a community member) is drafted, not yet sent.
   Original step: Chocolatey package refresh (#93): `chocolatey/tools/chocolateyInstall.ps1` URL and sha256 of
   the uploaded zip, `<version>` in `winflexbison3.nuspec`, then `choco pack`/`choco push` with the
   owner's API key. Then the winget manifest — that is what the reporters on #97 install.
8. ~~Close #97, #100, #95, #89, #73, #29 and #17 (all open with `done`).~~ Done 2026-11-27, closed
   as completed without comments. #93 (Chocolatey) waits until moderation approves 2.5.26. SourceForge
   updated the same day: 2.5.26 zip, `win_flex_bison3-latest.zip`, README.txt, default download. #96 is already closed;
   #6 stays open (see B).

---

## F. Line endings — full review

Prompted by the recollection that LF/CRLF has caused trouble here before. It has. Everything
below is verified against the git history, the shipped release binaries, and byte counts of real
output — not inferred from the source.

### What actually happened

| When | What |
|---|---|
| 2018-09-20 | `a32e862` (bison) and `31807e4` (flex) opened every generated output `"wb"`. Shipped as the 2.5.16 changelog line: *"write output flex/bison files in binary mode 'wb' that means use '\n' EOL not '\r\n'"*. |
| 2018-10-02 | `a3a2d74` additionally forced `stdout`/`stderr` to binary. |
| 2020-10-26 | `be28ee7` put that behind `WINFLEXBISON_BINARY_OUTPUT=Y`. PR #65 asked outright, *"Should we wrap the binary mode in an environment variable or can it go in as-is?"* — it was wrapped as a precaution. No bug report is attached to it. |
| 2019-02 (v2.5.17) | **The bison 3.3.1 re-vendor silently dropped the bison `"wb"` patches.** `scan-skel.c` — the file that writes the generated parser and header — went back to `"w"` and stayed there through v2.5.25. `print.c` (`.output`) and `print-graph.c` (`.dot`) reverted too. `print-xml.c` happened to survive. |
| flex | Never re-vendored after 2.6.4, so its 2018 `"wb"` patches are still intact. |

So LF output shipped in exactly one release — **2.5.16** — and every release from 2.5.17 to
2.5.25 has written CRLF parsers.

### Measured, not assumed

Same grammar through the shipped `win_flex_bison-2.5.25.zip` binary and the current `dev` build,
counting CRLF and LF bytes:

| Output | 2.5.25 (shipped) | dev |
|---|---|---|
| `.tab.c` parser | CRLF (1236) | LF (1236) |
| `.tab.h` header | CRLF (75) | LF (75) |
| `.output` report | CRLF (51) | LF (51) |
| `.dot` graph | CRLF (21) | LF (21) |
| `.xml` report | **LF (94)** | LF (94) |
| win_flex `.c` / `.h` | LF | LF (byte-identical) |

Two things fall out. The claim in the changelog is correct — the change is real and it is
bison-only, flex output does not move a byte. And 2.5.25 was *internally inconsistent*: four
output kinds CRLF, the XML report LF, because that one `"wb"` survived the re-vendor by luck.

### Why the fix is built the way it is

`f42c460` deliberately centralizes the binary mode in `xfopen()` (writes only; reads stay text so
CRLF *input* grammars still get their CR stripped) rather than re-patching each call site. That is
the right call precisely because the per-call-site version is what got lost in 2019, silently, and
stayed lost for nine releases.

### Follow-ups this review turned up

1. **~~Reword the changelog entry and release note.~~ DONE in the changelog (2026-10-25)** — it now
   leads the list and says this repairs what 2.5.17 lost, and that `--xml` and win_flex output do
   not change. The release note still needs the same wording at tag time.
   Original note: "now writes LF instead of CRLF" reads as a new
   policy. It is a repair of a regression that has been shipping since 2.5.17. Say so — and say
   that `--xml` output is unchanged, since it was already LF.
2. **~~Decide what `--update` / `--fixit` should do to the user's own grammar.~~ DONE (2026-10-25):
   it keeps the file's line endings.** `fixits_run()` checks the first line of the backup; a CRLF
   grammar is written with `"wt"` (text mode), which `xfopen()` now leaves alone, and an LF grammar
   stays LF. Test `winflexbison.update_keeps_line_endings` covers both; it failed before the fix
   (8 LF, 0 CRLF) and passes after. Catalogued under 6a. Original note: `fixits.c` reads the
   backup in text mode and writes through `xfopen(input, "w")`, which is now forced binary. Verified:
   a CRLF `.y` comes back **entirely LF**, not just on the lines that changed; the `.y~` backup keeps
   CRLF. This is the user's source file, not generated output, so the argument for forcing LF is much
   weaker there. Note this is not a regression anyone can have hit — `--update` was broken on Windows
   before this release (reproduced with the 2.5.25 binary: *"cannot backup: Permission denied"*) — but
   now that it works, it silently reformats the whole file. Suggested: exempt the fixits output.
3. **~~Add a gating test for the EOL guarantee.~~ DONE (2026-08-18).** Nothing in the CTest gate
   checked it: the golden-diff harness normalizes CRLF to LF before comparing
   (`tests/bison/run_bison_test.cmake`), the compile-run tests pass under either convention, and the
   only thing that would catch it — the MSYS2 autotest — is `allow_failures` in `.appveyor.yml`,
   i.e. deliberately non-gating. Added `winflexbison.bison_output_is_lf` and
   `winflexbison.flex_output_is_lf` (`tests/winflexbison/run_eol_test.cmake`): every output kind
   bison can write (`.tab.c`, `.tab.h`, `.output`, `.dot`, `.xml`) plus win_flex's `.c`/`.h` must
   contain no CR byte at all. Pure CMake, no MSYS2, runs in every cell, cannot skip.

   Verified in both directions, which is the part that matters: it passes on `dev`, and it **fails
   on the shipped 2.5.25 binary** — `g.tab.c contains 1327 CR byte(s)` — so it demonstrably catches
   the regression it exists for.

   A second pass feeds win_bison a grammar stored with CRLF (`tests/winflexbison/cases/crlf_input.y`,
   held CRLF by a local `.gitattributes` against the root's `* text=auto`) to guard the other half of
   the fix: reads stay in text mode, so a Windows-authored grammar must still work without leaking
   CRs into the parser. The test checks the fixture really is CRLF before using it, so a normalizing
   checkout fails loudly instead of quietly repeating the first pass.

   One trap worth recording: the CRLF fixture is committed rather than generated, because CMake's
   `file(WRITE)` translates LF to CRLF on Windows — writing `"\r\n"` from a script yields `"\r\r\n"`,
   and bison then correctly copies those stray lone CRs into the parser as ordinary text. That first
   draft of the test reported a tool bug that did not exist.
4. **~~Record the trap in `docs/specs/04-port-change-catalog/`.~~ DONE.** Catalogued as 6a
   ("Bison line-ending / binary I/O", marked upgrade-fragile): the `xfopen` write-mode forcing, the
   `_setmode` env-var gate and the `/dev/null` → `NUL` mapping, each with the replay grep to run
   after a bison re-vendor — so 2.5.17's silent loss cannot repeat unnoticed.
5. **Clarify `WINFLEXBISON_BINARY_OUTPUT`.** It now governs only `stdout`/`stderr`; generated files
   are unconditionally LF regardless of it. Either document that scope or reconsider the variable.

---

## G. License and package contents — review of 2026-09-08

Checked against the real artifact: `win_flex_bison-dev-vs-2022-x64-Release.zip` from AppVeyor build
1.0.177, not against the install rules alone.

### What actually ships

69 entries, 1.2 MB: `win_flex.exe`, `win_bison.exe`, `data/` (skeletons, m4sugar, xslt),
`custom_build_rules/` (the three rule triplets plus the doc images), `FlexLexer.h`, `COPYING`,
`COPYING.bison`, `COPYING.flex`, `COPYING.DOC`, `README.md`, `changelog.md`.

Two things worth recording as verified, not assumed:

- **Nothing stray.** `bin/Release/` is what CPack sweeps into the zip, and the test-executable
  redirect in `tests/CMakeLists.txt` is holding — no test binaries, no leftovers from earlier
  builds.
- **No runtime dependency.** Both exes import `KERNEL32.dll` and nothing else, so the package
  needs no VC++ redistributable. That is `USE_STATIC_RUNTIME=ON`, which CI sets and the release
  build must keep setting.

### Licensing: compatible, but the binaries are GPLv3+ — including win_flex

| Component | Where it ends up | License |
|---|---|---|
| flex sources (`flex/src`) | win_flex | flex BSD (3-clause, no advertising clause) — GPL-compatible |
| bison sources (`bison/src`) | win_bison | GPLv3+ |
| GNU M4 1.4.19 (`common/m4`) | **both exes** | GPLv3+ |
| gnulib incl. its regex (`common/m4/lib`) | both exes | GPLv3+ (this is gnulib's GPL copy, not the LGPL variant) |
| gnulib glthread (`common/misc/glthread`) | both exes | LGPL |
| bison skeletons (`data/`) | shipped as data | GPLv3 + the Bison special exception |
| m4sugar (`data/m4sugar`, from Autoconf) | shipped as data | GPLv3 + Autoconf exception |
| doc images under `custom_build_rules/docs` | shipped | GFDL 1.3 |

No incompatibility anywhere: BSD and LGPL both combine into GPLv3+.

The part that is easy to get wrong is **win_flex**. Upstream flex shells out to `m4`; this port
replaced that with in-process M4, so `win_flex.exe` contains GNU M4 and gnulib regex — confirmed by
probing the shipped binary for their strings. So the distributed `win_flex.exe` is a combined work
under GPLv3+, not a BSD binary. The Chocolatey nuspec already declares `GPL-3.0-or-later`; the
README is the piece that still reads as if flex ships under BSD.

**Generated output is unencumbered, and that was verified rather than assumed.** A parser generated
by the current build carries bison's full special exception, and the exception text appears in
exactly one file (`data/skeletons/bison.m4`) — the same place upstream 3.8.2 keeps it. The #95 patch
to `c.m4` did not disturb it.

### Findings, cheapest first

1. **~~README License section.~~ DONE (2026-09-08).** Rewritten: the four bundled projects with
   their licenses, the statement that both executables are GPLv3+ because M4 and gnulib are linked
   into them, and a paragraph saying generated scanners and parsers are not covered.
2. **~~No attribution for M4 and gnulib.~~ DONE (2026-09-08).** Both are now named in the README
   list, M4 with the reason it is in win_flex at all (in-process instead of a child process). The
   release note still needs the one-sentence version at tag time.
3. **~~The zip's README has broken links.~~ DONE (2026-09-08).** The two source-tree `COPYING`
   files are now absolute GitHub links, each naming the file the package ships it as
   (`COPYING.flex`, `COPYING.bison`), so the README reads correctly both in the repo and inside the
   zip. `COPYING` and `COPYING.DOC` stay relative — they sit at the root in both.
4. **~~`win_bison --version` said "Copyright (C) 2020".~~ DONE (2026-09-08).**
   `PACKAGE_COPYRIGHT_YEAR` in `bison/src/config.h` is now 2021, matching upstream 3.8.2's
   `configure.ac`. Rebuilt and checked; ctest 138/138.
5. **Port-authored sources carry no license header** (e.g. `common/misc/pid_tempname.[ch]`). The
   README covers "build scripts", which does not obviously include C sources. Either add headers or
   widen the wording.
6. **`data/local.mk` ships** — an Automake fragment with no meaning in a binary package. Harmless;
   drop it only if the package should be tight.
7. **`fl` and `y` are built but not installed**, so the zip gives no library to link generated
   scanners against. That is the check section B already flags for #6, and it overlaps #43.

Items 1 to 4 are done and on `dev`. 5 to 7 are judgement calls that can wait.

---

## The three decisions that gate everything else

1. **How much of section C goes in?** #95, #73, #29 and #89 are on `dev`; #96 is fixed and closed;
   #70 needed no fix (shipped in v2.5.25, now has the regression test it was missing). What is
   left of this decision: only #43 (recommend folding into the packaging step).
2. **~~Are the section D pull requests resolved before or after the tag?~~ DECIDED (2026-11-27):
   neither — they are left as they are.** So are #6 and #43 (decision 1's leftover).
3. **~~Does `--update` keep the user's CRLF?~~ DONE (2026-10-25): yes, see F.2.** This one is a release blocker in the
   sense that it changes what a shipped feature does to a file the user owns, and it is much
   cheaper to settle now than to change again in 2.5.27. Recommendation: exempt the fixits output
   from the binary forcing, and add F.3's gating EOL test in the same change.
