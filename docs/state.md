# State of the implementation

**Purpose.** This is the resume document: what exists, what is proven, what is
suspected, and what to do next. It was written at commit `c2f791a`
(2026-10-28) with a clean tree and a green gate. Update it when the picture
changes, not every commit.

**Recent priority change.** Interactive use now outranks script conformance.
The conformance backlog is still the largest body of measured truth about where
the shell misbehaves, but it is no longer the work queue — see
[§8](#8-next-steps-in-order) for the interactive-first order.

---

## 1. Getting back to a working loop

```sh
export CARGO_HOME=/tmp/baash-cargo-home CARGO_TARGET_DIR=/tmp/baash-target
cargo build -p baash -p baash-spec

# the gate that must pass before a merge
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- --deny warnings
cargo test --workspace --all-features
cargo test --workspace --all-features -- --list | grep -c ': test$'   # 1161

# conformance
target/debug/baash-spec --shell target/debug/baash --ratchet   # must be >= baseline
target/debug/baash-spec --shell target/debug/baash --compare bash --json /tmp/rep.json
```

`baash-spec --json` writes per-case results; the per-file failure histogram that
drives triage is built from it (see `docs/roadmap.md` for the shape of the
query). **Regenerate triage every wave** — the map changes on every merge, and
a stale brief has already cost two wrong scopes (arrays: 54 vs real; namerefs:
4/32 vs 4/33).

**Two environment traps.**

* The checkout path contains `ß`. Linking fails if crate or worktree paths are
  non-ASCII, so worktrees live at `/tmp/baash-wt-*`.
* Several `baash-vm` test binaries lose their libtest summary when stdout is
  redirected, so `cargo test` alone under-reports. Always take the count from
  `--list | grep -c ': test$'`.

## 2. Where the numbers stand

| measure | value |
|---|---|
| comparable cases | **2344 / 2787 = 84.1 %** |
| strict (primary expectation only) | 2292 / 2787 = 82.2 % |
| failing | 443 |
| timeouts | 0 |
| of the whole suite (3971 cases) | 56.3 % |
| as a fraction of bash's score | 2344 / 2577 = 91.0 % |
| share of the bash gap closed since 1013 | 1331 / 1564 = 85.1 % |
| our test count | 1298 |

Measured with `bash 5.3.20` as the comparison shell, harness forced to
`LC_ALL=C` (bash scores *worse* under `C.UTF-8`: 2574 → 2435, so the C locale
is the fair denominator). We pass 73 cases bash fails; bash passes 306 we fail.

**1184 skipped** cases: 745 from the ysh-only suite files, 417 marked
`our_shell: ysh`, 22 needing a `python2` helper we do not provide. 100 % is not
a meaningful target: bash itself scores 92.4 %, and 53 of our passes come from
`## OK <shell>` alternatives rather than the primary expectation — which is
exactly the 82.2 % vs 84.1 % split, and why both numbers are ratcheted.

Baseline lives in `crates/baash-spec/baseline.txt` (`total = 2344`,
`strict = 2292`). `--ratchet` exits 1 below either, 2 if it cannot measure.

**The W1 drop is expected.** Removing job control failed seven Oils cases that
exercise `%` specifications, `jobs -p` and `kill %job` (one trap case improved
as a side effect); the pivot accepts a lower number as the price of deleting
the machinery. Future waves re-baseline the same way.

**The history drop is expected too.** Replacing the history *file* with a
database cost seven cases and gained one (1968/1914 → 1962/1908): `history
-w`/`-r`/`-n`, `HISTSIZE` shrinking, `fc -l` on an empty ring, and the two
`HISTFILE=my-history` interactive cases. A case that expected `fc` to reject
too many arguments now passes because `fc` does not exist (status 127). The
count was diffed case by case against the previous commit; nothing else moved.

### How it is built and checked

One toolchain, pinned in `flake.nix` (`rust-overlay`, Rust 1.99.1), serves the
dev shell, the checks and the release build; `crane` builds the dependency graph
once so the checks share it.

`nix flake check` is the gate, and it holds what a derivation can hold:

| check | what it is |
|---|---|
| `build` | the package, which also installs `baash-spec` |
| `fmt` | `cargo fmt --check` |
| `clippy` | `cargo clippy --deny warnings`, workspace, all targets and features |
| `licenses` | `cargo deny check --deny warnings licenses` against `deny.toml` |
| `windows` | `packages.<system>.windows`: the `x86_64-pc-windows-gnu` exe |
| `module` | the NixOS module: a generated system config, run in the shell it installed |

Two things stay jobs, for reasons the sandbox dictates:

* **The test suite.** The `interactive_*` tests drive a real pty. In a build
  sandbox `openpty` succeeds and reads then hang, so the suite runs on a real
  `/dev/pts` instead, via `nix develop --command cargo test`.
* **Conformance.** 18 cases read the machine rather than the shell — hostname,
  tzdata, effective uid, wall-clock timers — so a sandbox measures 2326 where a
  real environment measures 2344. The job runs the *nix-built* binaries in the
  runner's environment, which is the environment the baseline was recorded in.

The Windows derivation is the reason the old CI job shrank from a `nix shell`
package list to `nix build .#windows`: rustup, zig, cargo-zigbuild, the host
`cc` and the resource compiler are all inputs of the derivation now.

GitHub is a mirror, not the source of truth, so its workflow
(`.github/workflows/ci.yml`) runs the same three gates with a rustup toolchain
and no nix — the build has no C dependencies, so that is enough, and it keeps
the mirror fast. Releases live there: a tag `vX.Y.Z` re-runs that gate, builds
three executables from the flake (`.#portable` for x86_64 and aarch64 Linux,
`.#windows` for Windows) and publishes them bare, with checksums, and the first
job refuses a tag whose version disagrees with `Cargo.toml`. The assets are the
binaries themselves and not archives: the icon theme and the launcher entry stay
in the package, because a download is not an install. Cutting one is `just
release <version>` — `cargo-release` with `release.toml` — so the manifest bump,
the commit and the tag cannot drift apart.

The two Linux executables are linked against glibc 2.17 through zig rather than
against the store's glibc, because a binary whose interpreter is
`/nix/store/…` runs on the machine that built it and nowhere else. They are not
static musl: that removes the loader and costs 10–40 ms per second of typing
(`performance.md`). The aarch64 binary is *built*, not observed on hardware —
it executes under `qemu-aarch64`'s user emulation, and the two platforms that
have actually been run are the two in `portability.md`, so it should be treated
as unverified until a guest runs it.

## 3. Layers

72 924 lines of `src` across 15 crates — the raw line count under each crate's
`src` tree, tests beside it not included.

| crate | lines | responsibility |
|---|---|---|
| `baash-sys` | 4843 | the only `unsafe`. fork/exec (`posix_spawn` by default), descriptors, pipes/pty, signals, libc regex, global `fork_gate()`; descriptors, termios and `wait` go through `rustix`, and the 77 remaining blocks are leaf syscalls or `posix_spawn` plumbing |
| `baash-syntax` | 6678 | lexer + recursive-descent parser producing `Word`/`Command`; the superset grammar |
| `baash-lang` | 12422 | shell *text* semantics: word expansion, patterns (`baash-pattern`), parameter operators, prompt escapes, arithmetic; no I/O |
| `baash-runtime` | 13084 | shell *state*: variables/arrays/namerefs, options, builtin registry and state-only bodies, traps bookkeeping, completion registry, `declare -p` rendering; re-exports the history ring |
| `baash-history` | 1338 | command history: the session ring (navigation, numbering) and the SQLite database behind it, written from its own thread |
| `baash-vm` | 15036 | the evaluator (tree-walking) and everything that needs both state and syscalls: command execution, redirection, child processes, traps |
| `baash-pattern` | 4197 | Thompson-NFA glob: `O(n·m)`, never exponential; `extglob`/`nocasematch`/`utf8` flags |
| `baash-diag` | 1946 | diagnostic model and miette rendering; error-code space |
| `baash-complete` | 4074 | completion engine: providers, contexts, nucleo ranking, menu layout |
| `baash-complete-data` | 927 | generated carapace tables: 916 command trees, 58k options and one-line descriptions, compiled in behind the `carapace` feature; no dependencies |
| `baash-repl` | 3470 | line editor, key decoding, history navigation, prompt adapter, renderer, terminal abstraction |
| `baash-picker` | 957 | the full-screen fuzzy picker: query, nucleo ranking, the alternate-screen frame; no terminal, no shell |
| `baash-utils` | 244 | 41 embedded coreutils (uutils 0.8 subcrates), plus `clear` and the five that run in a child (`awk`, `grep`, `sed`, `find`, `xargs`): the `builtin-utils` fallback used when `PATH` finds nothing; on by default for Windows, opt-in on Linux. The set and its measured cost are `portability.md` §6 |
| `baash-highlight` | 386 | syntax highlighting (token → style), shared with the editor |
| `baash-spec` | 3249 | the Oils-suite runner, comparator, ratchet |
| `baash` | 1971 | the binary: argument parsing, startup files, REPL loop, history ownership swap |
| `baash-tools` | 16 | dev helpers |
| `baash-bench` | 388 | the `=~` benchmarks: engine-level compile/match, and the in-shell loop against bash |

**Where a change belongs.** Builtins: `baash-vm/src/tree/builtins.rs` plus its
registry. Expansion: `baash-lang`. Lexing and word syntax: `baash-syntax`.
Anything that differs by platform: `baash-sys` (`fd.rs`/`term.rs` versus
`windows.rs`/`console.rs`, the neutral grammar in `paths.rs`). Editor, keys,
rendering: `baash-repl`. Candidates and ranking: `baash-complete`. The picker's
screen and matching: `baash-picker`, because both `Ctrl-R` (above `baash-repl`)
and the `baashzf` builtin (below `baash-runtime`) show it. The layering
is `DESIGN.md` §4.1, and `baash-sys` is the only crate permitted `unsafe` — it
denies undocumented blocks.

The evaluator is the runtime, and for now the only one: the bytecode backend is
deferred until the bash surface is smaller (`docs/direction.md` §2), with the
design kept in `DESIGN.md` §5. Dispatch is not where a shell spends its time — a
statement ends in a word expansion or a syscall — so a second engine today would
buy a few percent and cost a permanent agreement between two implementations.

## 4. The interactive shell today

`baash -i` (or a terminal on stdin) runs `baash::run_repl`, which owns the loop and
delegates everything else: line editing to `baash-repl`, execution to the
`Interp`, completion to `baash-complete`.

**Works** (verified under a real PTY, `script -qec`):

* prompt, per-keystroke editing, backspace, arrows, Home/End/Delete;
* **the prompt comes from the shell**: `PS1`/`PS2` are read from the shell's
  variable table before every line, so an rc file, an exported `PS1` and a
  `PS1=` typed at the prompt all take effect at the next prompt; the escapes
  (`\u \h \w \W \$ \! \# \j \l \d \t …`) read the shell's logical
  `PWD`, its background children (`\j`) and its history ring; `\!` is the
  number the line will get and `\#` bash's command number;
* **the stock prompt is tide-like**: while `PS1` is still the built-in
  `\s-\v\$ `, the rendered prompt is
  `~/sr/gith/fo/nixos-config master ↑23 !2 ?5 $` — the abbreviated `$PWD`
  (outer components shortened to their shortest unique prefix, the last one
  whole, `$HOME` as `~`), the git branch (read from `.git/HEAD`, following a `.git` file and `packed-refs` for
  worktrees; a detached `HEAD` is its seven-character commit id), then `↑N`
  commits ahead of the upstream and `↓N` behind it, `!N` modified tracked files
  and `?N` untracked files, each omitted at zero, then `$` (`#` for root). The
  segments are one space apart and the marker is followed by one plain
  (unpainted) space. The last command's duration joins the line before the
  marker when it took 500 ms or more, or when `PROMPT_DURATION` says so, and a
  command longer than `BAASH_NOTIFY` seconds (off by default) asks the terminal
  for a desktop notification when it ends.
  counters come from a `gix` status and commit-graph walk on a worker thread,
  rate-limited to 500 ms, coalesced and capped by a 2 s deadline; the prompt
  paints the last completed refresh, so a cold or huge repository never delays
  it, and a `cd` drops the previous directory's counters rather than showing
  them (`docs/prompt-watch.md`). On a terminal the segments use ANSI SGR
  colours
  (blue directory, bright cyan last component, green branch, yellow `↑`/`!`,
  red `↓`/`?`/`#`); `NO_COLOR` gives the same text uncoloured. The glyphs,
  when `PROMPT_ICONS` asks for them, are width 1, and the editor measures the
  prompt with `unicode-width`, so the cursor column survives them. The
  directory segment keeps the root it is under, drive included (`C:~/sr/gith/fo`,
  `C:/Windows`, `E:/`, `//srv/share/Projects`), because on Windows the same
  abbreviated path can name a directory on any drive. It is built from bytes in one pass, so non-UTF-8
  paths render exactly and nothing in the prompt is expanded twice. The `PS1`
  *variable* keeps bash's value, so `${PS1@P}` and the conformance
  `default PS1` case are unchanged. An explicit `PS1` wins and is rendered by
  the ordinary escape expander;
* **a parse error is visible before Enter**: while a line is edited, the parser
  is asked about the whole logical buffer on each keystroke and a *certain*
  error — `echo )`, a stray `fi` — marks its span (bright red, underlined) and
  explains itself on one row under the line. An unfinished line (`if x; then`,
  an open quote) says nothing, and the whole buffer is checked rather than the
  live segment so a `fi` that only makes sense after its `then` is not called
  an error on its own (`docs/contracts.md`);
* **`promptvars`** (`shopt`, on by default): the decoded prompt is expanded a
  second time as if double-quoted, so `PS1='$PWD $ '` and
  `PS1='$(date +%H:%M) $ '` work and `$(…)` runs at prompt time; with the
  shopt unset nothing is expanded;
* **`PROMPT_COMMAND`** (string or indexed array) runs before each primary
  prompt, and its stdout appears above the prompt — including output that does
  not end in a newline, which is terminated so the editor's column arithmetic
  holds;
* **`Ctrl-R` opens the full-screen fuzzy picker**: the query on the top row,
  ranked matches (subsequence, case-sensitive when the query has case, scored by
  `nucleo-matcher`) under it, `matches/candidates` pinned to the bottom, on the
  terminal's alternate screen. `Enter`/`Tab` accept the choice **onto the line**
  for editing — they never run it — `Esc`/`Ctrl-G` leave the line alone,
  `Ctrl-C` abandons it, and one `Ctrl-Z` puts back the line the picker opened
  from. Candidates are the ring plus the newest database rows, de-duplicated,
  newest first (`docs/contracts.md`);
* **`baashzf`**, the same picker as a filter: `ls | baashzf` prints the chosen
  line, `2` when it cannot run (no terminal, `TERM=dumb`, or the terminal on
  standard input) and `130` when it is cancelled;
* **bracketed paste that is data is quoted** — a pasted URL with `&`, `$` or a
  backtick reaches the command as one argument — and **`Ctrl-Z`/`Ctrl-_` undo**
  the line, one step per paste and one per run of typed characters, with
  `Ctrl-Shift-Z` redoing and one `Backspace` taking a quoted paste's quotes off
  (`docs/contracts.md`);
* **`PS2` continuation** — `for x in a b; do` ⏎ shows `> `, and the assembled
  command runs correctly after `done`;
* entering commands, running programs, `$((…))`, `exit`;
* syntax highlighting (raw mode, `baash-highlight`, colour decided by fd 0);
* **completion on `Tab`**, fish-like as well as bash-shaped:
  * the first Tab inserts the candidates' longest common prefix when it
    extends the typed word; the second opens the menu (a menu also opens on the
    first Tab when there is no new prefix to add), and one candidate is
    inserted directly without a menu;
  * the menu is fuzzy (`nucleo-matcher`; typed prefixes always outrank fuzzy
    matches), columnar with a description column, and degrades to one clipped
    column on a narrow terminal. Tab/Shift-Tab (and Up/Down, `Ctrl-P`/`Ctrl-N`)
    cycle, Enter inserts, Esc closes. It is painted *under* the line with the
    cursor left on the line, and typing clears it in place instead of
    repainting the prompt below it: the frame is measured before it is
    painted, so the menu and the ghost text only ever get the rows left below
    the line;
  * command position is the deduplicated union of aliases, functions,
    builtins, keywords, `PATH` executables and variables, so `ec<TAB>` has
    `exec` and `fo<TAB>` has `for` (once per name, in bash's order);
  * variables: `$HO<TAB>` → `$HOME`, `${HO<TAB>` → `${HOME}` (bash closes the
    expansion), `$` alone lists names; `$?`, `$#`, `$@`, `$*`, `$$`, `$!`,
    `$-` and `$0`–`$9` are offered even though they are parameters rather than
    variables;
  * paths and directories, with insertion quoting from `baash_lang::quote` that
    round-trips a space, `$`, a quote, a newline and non-UTF-8 (a file
    `a b$c` inserts as `a\ b\$c`); a directory ends in `/` and adds no space;
  * **programmable completion** from `complete`: `-W` word lists, the `-A`
    actions the engine can answer, `-P`/`-S`,
    `-o nospace|default|bashdefault|dirnames|plusdirs`, and `-F` functions run
    in the shell with `COMP_LINE`/`COMP_POINT`/`COMP_WORDS`/`COMP_CWORD`/
    `COMP_TYPE`/`COMP_KEY` set and `COMPREPLY` read back; `cd`-like commands
    complete directories;
  * history: at a blank command word the menu lists whole previous commands,
    newest first and fuzzy-ranked (the fzf-like picker); once a command word
    exists, history contributes words rather than whole lines. Ghost text
    offers the newest continuation of the line and is accepted with
    Right/End, dismissed with Esc for the current line (typing brings it
    back); Tab is the completer's key and never accepts it, not even when
    the completer has nothing to offer; `shopt -u autosuggest` turns the
    ghost text off for good, in `config.sh` or at the prompt;
* **history as a shell feature**: one ring shared by the editor and the
  `history` built-in (`baash-history`), backed by an embedded SQLite database;
  `history [n]`, `-c` and `-d`; `Up`/`Down` navigation and ghost text. Numbers
  are the row ids, seeded from the newest 1000 rows of every session. There is
  no history file: `HISTFILE`, `HISTSIZE`, `HISTFILESIZE`, `HISTCONTROL`,
  `HISTIGNORE`, `HISTTIMEFORMAT`, `history -a/-n/-r/-w/-p/-s` and `fc` are
  gone. The `histappend` shopt is accepted and inert, because the database
  appends every command and a stock `.bashrc` sets it. The database lives in
  `$XDG_DATA_HOME/baash/history.db` (`%LOCALAPPDATA%\baash\history.db` on
  Windows), `BAASH_HISTORY_DB` overrides it, and an empty value disables
  persistence;
* **history expansion**: `!` events are rewritten before parsing by the pure
  `baash_lang::histexpand` module and only in an interactive reader whose
  `histexpand` *and* `history` options are on (`-H` is part of `$-` for every
  interactive shell; a `-c` string and a script never expand). `!!`, `!n`,
  `!-n`, `!string`, `!?string?`, `!#`, `!$`/`!*`/`!^`/`!%`, `!:n`, ranges,
  `:h :t :r :e :p :q :x :s/…/…/ :gs/…/…/ :&`, and `^old^new^` are implemented
  with bash 5.3.20's measured quoting rules (single quotes and `$'…'` inhibit,
  double quotes do not, an odd backslash run escapes the `!`, a `#` comment is
  skipped, here-document bodies are not expanded). The ring stores the
  expanded line; a failed event abandons the line without recording it; `:p`
  prints it without running it and still records it. `shopt -s histverify`
  reloads the expansion into the editing line (the editor's
  `set_initial_line` seam) instead of running it;
* `Ctrl-C` on a line → discards it, `$?` = 130; `Ctrl-D` on an empty line →
  exit 0; `Ctrl-C` while a command runs → the command aborts at its next
  command boundary (a loop stops, a `$( … )` body stops and the line is
  abandoned), `$?` = 130, and the session, its variables and its history stay
  (`crates/baash/tests/interactive_signals.rs`);
* **no job control** (W1, `docs/direction.md`): the shell and its children
  share one process group, so `Ctrl-Z` stops the child and the shell together,
  as bash does with `set +m`. There is no job table, no `%` specifications and
  no terminal handover. `fg`, `bg` and `disown` remain known names but report
  `BAASH-E0302` (`CAPABILITY`) with status 1; `%1` operands to `wait`/`kill` do
  the same, and so does a job operand to `jobs`. A bare `jobs` lists nothing and
  returns 0, as bash does with an empty table — `starship_precmd` calls
  `jobs -p` on every prompt. `set -m`/`set -o monitor` is accepted and inert. The `Ctrl-C`
  path is unchanged: the child dies, the shell survives and `$?` is 130; the
  child's `SIGINT` death also aborts the command that ran it, so
  `while true; do sleep 5; done` stops after one key
  (`crates/baash/tests/interactive_signals.rs`);
* `$!`, `wait` (pids, and bare `wait` for all live children) and `kill` (pids
  and signals) for children *this* shell started;
* `--rcfile FILE` / `--norc`; startup reads the shell's own defaults first
  (`config/config.sh`, or `$XDG_CONFIG_DIRS/baash/config.sh` when a distributor
  installs one) and then the user's file — `$XDG_CONFIG_HOME/baash/config.sh`
  (`~/.config/baash/config.sh`), or `~/.bashrc` when there is none (see §9).

**Missing, in order of how badly it hurts an interactive user:**

1. **Directory stack.** `pushd`, `popd`, `dirs` missing.
2. **Small but common builtins.** `umask`, `let`, `times`, `ulimit`, `enable`.
   `printf`, `pwd`, `test`, `[` are served from `PATH` — exec-able by design,
   but that means no `printf -v` and no `%q` portability, and `pwd` ignores
   `-P`/`-L` semantics.
3. **Editor depth.** No undo and no `vi` mode (`set -o vi` sets a shopt today
   but the editor ignores it). Bracketed paste appears in the key decoder
   (`Paste` in `key.rs`) but is unverified.
4. **Search depth.** The picker has no `Ctrl-S` forward search, no preview
   pane and no multi-select, and a row is truncated at the terminal width rather
   than scrolled sideways, so a match past the right edge is not visible.

**Known prompt limitations** (measured or deliberately deferred):

* The rendered stock prompt and the `PS1` variable differ on purpose: `$PS1`
  and `${PS1@P}` still report bash's `\s-\v\$ `, because the conformance suite
  reads that value, while the interactive renderer draws the tide-like
  prompt. A script cannot see the rendered form through `$PS1`.
* The stock prompt's counters are the last completed refresh, not a snapshot
  taken at this instant. That is deliberate: the refresh is an in-process
  `gix` walk on a worker, at most once per 500 ms with a 2 s deadline, and the
  prompt never waits for it. A change made while the line is idle appears when
  the walk lands — a worker completion writes the editor's wake pipe, so a `cd`
  into a repository shows its counters in about 60 ms rather than at the
  one-second backstop (which remains as the fallback) — or at the next prompt.
  If the walk hangs, the counters stay stale; the prompt is unaffected.
* `\s` is `baash`, so the conformance case that greps for `bash|osh` still
  fails; `\v`/`\V` report the crate version, `\v` with the patch level
  dropped (`0.1` / `0.1.0`).
* With `set -e`, a failing `PROMPT_COMMAND` exits bash and does not exit this
  shell; the status is ignored.
* `PROMPT_COMMAND`'s stdout is captured and re-emitted so the prompt always
  starts on a fresh line. bash leaves the prompt on the partial line instead
  (`partialP> `), and a command that writes to `/dev/tty` bypasses both the
  capture and bash's column tracking. stderr is not captured, so output
  interleaving with a captured stdout command can differ.
* `${x@P}` reports `\!` as the number of the line already recorded, so under
  `set +o history` or in a script (which records nothing) it can print `0`
  where bash prints the next number. The interactive prompt is unaffected.
* `$?` is restored after the prompt is rendered, so a prompt substitution does
  not change the status the next command sees; a *later* `$(…)` inside the
  same `PS1` can see the status the earlier one left.
* `\j` now counts live background children rather than jobs: it is 0 before a
  `&` child is tracked, 1 while it is, and 0 again after `wait`, in the prompt
  and in `${PS1@P}` alike. Without job control there is nothing else to count.

**Known history limitations** (measured or deliberately deferred): history
numbers are the database's row ids and are never reused, so `history -c` leaves
gaps (and the table keeps tombstones until the startup prune); another shell's
command can take the number `\!` would have predicted between the prompt and
the next insert;
`history -d` leaves a gap instead of renumbering; a running shell sees another
shell's commands only after a restart, because the ring is seeded once;
`shopt -s histreedit` is
accepted but a failed expansion abandons the line rather than reloading it for
editing (`histverify` *is* implemented); `:G` (per-word substitution) is not
implemented and reports an unknown modifier; the conformance suite's
interactive history cases mostly still fail on the bash-only `^D` marker, not
on history behaviour.

**Known job-control gaps** (deliberate, not defects to rediscover): there is no
job control, so `%` specifications and `fg`/`bg`/`disown` are capability errors
(`jobs` lists nothing and succeeds), `Ctrl-Z` stops the shell with its child,
`disown -h` no longer exists
and the shell does not send `SIGHUP` to background children on exit. `$!` for a
background pipeline is the one subshell this shell forks, not bash's last-stage
pid.

**Known completion limitations** (measured against bash 5.3.20; not defects to
rediscover):

* **`complete -F` runs; `-C` and `-G` do not.** The read loop asks a
  `ShellCompletion` hook first (`Editor::read_line_with_shell`), and
  `crates/baash/src/complete.rs::ShellCompleter` runs the function with the
  interpreter: `COMP_LINE`/`COMP_POINT`/`COMP_WORDS`/`COMP_CWORD`/
  `COMP_TYPE`/`COMP_KEY` set, the function's `$1`/`$2`/`$3` as bash passes
  them, the rule's `-o` options in force for `compopt`, and `COMPREPLY` read
  back. The function's standard output is captured (the `$(…)` mechanism) so it
  cannot land in the editor's unflushed raw-mode frame, and it is painted above
  the prompt where bash puts it — the frame is cleared, the output written,
  and the single redraw after it paints the insertion and the menu, which is
  what keeps a function's `echo` from erasing the line being completed.
  `-C` (run a command) and `-G` (expand a glob) are still not run; a rule whose
  only source is one of them is reported as absent, so the command keeps the
  default completion.
* `-W` word lists in a `complete` rule are split on `IFS` but **not expanded**:
  expansion is shell code, and doing it at prompt-refresh time would run `$(…)`
  on every prompt. A `complete -W '$list'` therefore offers the literal
  `$list`. (`compgen -W` *is* expanded, because it runs as a command, and that
  is the form bash-completion uses.)
* **File completion expands the directory part and keeps the word.** `compgen
  -f`, `-A file`/`directory` and the editor's file provider expand `~` and
  `$name` in the directory — `~/Doc⇥` gives `~/Documents` in the editor,
  `compgen -f -- '$HOME/Do'` gives `$HOME/Documents` — and never run a
  `$(…)`/`` `…` ``/`$((…))`/`<(` spelling.
  Two consequences: a word that begins with `$NAME` is claimed by the editor's
  variable completion before the file provider is asked, so `cat $HOME/do⇥`
  lists variables (bash completes the path; `compgen -f '$HOME/…'` does
  expand); and `compgen -C` reports `BAASH-E0511` instead of running the
  command.
* `complete -p -D`/`-E`/`-I` print the whole table instead of the named
  default/empty/initial spec, and `complete -D` with no action is a usage error
  where bash installs an empty default spec. The named form, `complete -p NAME`,
  matches bash: one line per name that has a spec, `no completion specification`
  for each that does not, and status 1.
* **bash-completion works, and the library is inside the binary.** The 2.18
  library sources with status 0 and its `-D` loader is honoured (status `124`
  retries the completion after the loader installs the command's script), so
  the scripts written for bash complete here. It is compiled in
  (`crates/baash/src/bash_completion.rs`, feature `embedded-bash-completion`,
  embed folder `vendor/bash-completion/`) and **mounted in memory** at
  `/__baash__/bash-completion`, so Tab works on a machine with none installed —
  which is what makes a single `baash.exe` enough on Windows — and nothing is
  written to disk (`baash_runtime::vfs`; `source`, the file predicates and
  pathname expansion consult it). `config/config.sh` sources a copy the system
  installed first and the mounted one last; `BAASH_BASH_COMPLETION` names one
  explicitly, `BAASH_EMBEDDED_BASH_COMPLETION` names the mounted copy, and
  `BAASH_NO_BASH_COMPLETION=1` turns it off. On NixOS the flake's module
  (`programs.baash.bashCompletion`, `nix/module.nix`) names the pinned
  `pkgs.bash-completion` in `BAASH_BASH_COMPLETION`, because the "a
  distribution's copy wins" rule has a distribution copy to win with there. The
  feature is on for Windows and off elsewhere: a package manager there
  installs the library, and `--features embedded-bash-completion` is the
  self-contained build. `-C`/`-G` are still absent, and a
  function runs to completion with no deadline (bash has none either, so a slow
  script delays that Tab).
* **The Windows console boundary stopped losing handles.** Three defects that
  only a console session shows: the editor cached the process's standard-handle
  *number*, and `_dup2` on descriptor 1 replaces that handle, so any command
  substitution around an *external* command left a stale value and the next
  prompt died with "the handle is invalid" (`ok(7)` → `INVALID(6)` measured by
  a probe; with no child in between Windows reuses the number and the bug
  hides); a child's stdio took ownership of the shell's descriptor, so
  `cmd /c echo hi 2>&1; echo after` lost the `after`; and `Ctrl-C` during a
  command ran the default console handler, which is `ExitProcess`. The console
  now owns duplicated handles, every child gets descriptors 0–2 (duplicated,
  `NUL` when closed), and an interactive shell
  installs a `SetConsoleCtrlHandler` that keeps it alive while the child dies —
  `$?` is 130 because `STATUS_CONTROL_C_EXIT` maps to `Signaled(SIGINT)`. The
  handler also records each delivery in a latch the interpreter drains at its
  command boundaries — and polls at a loop top and inside a blocking `read`,
  `wait` or embedded `sleep`, where no boundary is reached — so an in-process
  loop stops, a `trap INT` runs and a sleeping `sleep` ends on the key, just as
  a blocked `SIGINT` does on Unix. A *stream filter* that cannot be stopped in
  process at all (`cat` on a console or fifo) runs as a child of an interactive
  shell and dies of the key, like `grep`/`sed`; a script keeps it in process.
  `docs/portability.md` §9 records the measurements, the rejected alternative
  (poking the worker's syscall) and what is still coarse (`Ctrl-\` has no
  equivalent).
* **On Windows the library is there, and `=~` now has an engine.** Verified on
  the guest: the exe mounts the tree in memory (no file, no cache directory),
  the framework sources, an embedded script registers its rule, a user's
  `~/.bash_completion` runs and returns candidates, and `> /dev/null` /
  `>> /dev/null` / `< /dev/null` work (`open_cloexec` translates the device,
  which 556 of the 1097 scripts and the framework itself depend on).
  `[[ … =~ … ]]` used to be `BAASH-E0204` there, and 46 scripts use it — `tar`'s
  option parser among them. MinRX (`Engine::Minrx`, the platform default on
  Windows) now compiles those patterns, so `tar` completes. It is not glibc: a
  backreference is a literal, `{,n}` is rejected, and a nested-capture tie-break
  can name a different (still valid) extent — `docs/contracts.md` records the
  234-case measurement. `--regex-engine system` is a usage error on Windows.
* **A `carapace` binary on the shell's `PATH` is asked before the tables are.**
  Tab starts `carapace <command> export …` and the editor polls it from its wait
  loop, so the prompt stays live; a keystroke kills and reaps the child, 500 ms
  bounds a silent one, and a non-zero exit, invalid JSON, an empty `values`
  array or a timeout all fall through. The precedence is external carapace →
  static tables (only with the `carapace` feature) → `complete -F` → the data
  engine; the binary is found through the shell's own `PATH`, so `PATH=` changes
  what Tab does. `BAASH_CARAPACE_SKIP` names commands (`*` for all) that stay
  with the shell's own rules instead, both carapace tiers included; it exists
  because carapace's `ActionFiles` fallback for a slot it has no spec for used
  to shadow a precise `complete -F` script for the same command (`just switch
  <TAB>` listing files instead of hosts is the case that found it). Measured at
  20.8 ms for a static answer and 30.7 ms for a dynamic one
  (`docs/performance.md`), against 0.7 ms when the tables answer.
  Not done there: the runtime provider is not consulted for the command word,
  redirects, assignments or substitution bodies, and carapace's `messages` are
  not shown. The NixOS module installs `carapace` by default
  (`programs.baash.carapace.enable`), so a machine whose `PATH` is the system's
  has the binary without the user adding it.
* **Version skew is now the *system* library's problem.** The 229
  per-command scripts this machine installed are older than 2.18: 58 of them
  call `_init_completion`, which 2.18 renamed to `_comp_initialize`, so those
  report "command not found" here exactly as they do under the 2.18 library in
  bash. The embedded copy is version-consistent (its own `startup-core` ships
  the v2 names), which is the argument for preferring it when a system copy is
  absent. Tools that ship their own completion (git, docker, kubectl, systemd)
  are not part of bash-completion on any platform: on Windows they complete
  only if the tool installs the script and `BASH_COMPLETION_COMPAT_DIR` or
  `BASH_COMPLETION_USER_DIR` points at it.
* `-A setopt`, `shopt`, `user`, `group`, `hostname`, `job`, `service`,
  `binding`, `enabled`, `disabled`, `running` and `stopped` offer nothing at
  Tab: the engine has no shell state for them (`compgen -A` still answers them
  from the runtime).
* `complete -G`/`-X` are not applied at Tab, and no rule is applied to a
  redirection target or an assignment value (those are filenames/words).
* Array subscripts (`${arr[`) are not completed. bash 5.3.20 rings the bell
  there too, so this matches the reference rather than missing a feature.
* The fuzzy tier means a menu can be wider than bash's: `$HO<TAB>` lists
  `$HOME` first and then fuzzy matches such as `$DSH_HOME`. That is the
  recorded `DESIGN.md` §6.5 ranking decision, not a prefix-matching bug.
* `case` tags are still only the catch-all `*)`: nothing tracks the arms of the
  enclosing `case`, so `CaseTagProvider` stays at its default.
* `compgen -A signal` prints the runtime's short names (`HUP`) while the Tab
  menu uses bash's spelling (`SIGHUP`); the runtime spelling is the outlier.

**Known-untested:** whether the line editor is restored correctly when a child
leaves the tty in raw/cbreak mode; and an interactive shell started in the
background (`baash -i &`), which now shares its foreground group with no terminal
handover at all. `Ctrl-C` on a foreground command is covered by
`interactive_signals.rs`; `Ctrl-Z` is deliberately unhandled (it stops the shell
too) and is not tested. Terminal resize is covered:
`interactive_prompt.rs` sends `SIGWINCH` at a real prompt and reads the
repainted frame.

Harnesses: `crates/baash-sys/tests/pty.rs` (real pty, termios, window size,
`become_session_leader`), `crates/baash/tests/interactive_signals.rs`
(`Ctrl-C` end to end), `crates/baash/tests/interactive_history.rs`
(history persistence), `crates/baash/tests/interactive_history_expansion.rs`
(`!!`, designators, quick substitution, `:p`, `histverify`, `set +H`, failed
events, and the expanded ring contents at a real prompt), `crates/baash/tests/interactive_prompt.rs` (the rendered
prompt, `PROMPT_COMMAND`, prompt escapes, `PS1` from an rc file and from a
command, `Ctrl-R` end to end, the prompt marks and titles, click coordinates,
resize repaint, `Ctrl-L`, OSC 52, the unambiguous-keyboard request pair and the
picker `Ctrl-R` opens), `crates/baash/tests/interactive_baashzf.rs` (`baashzf`
end to end: a piped list, the alternate screen, a chosen line, and the
cancelled/empty/refused statuses), `crates/baash/tests/interactive_complete.rs`
(variable, keyword, function, `complete -W`, directory, `-o default`, history
and quoted-filename completion at a real prompt),
`crates/baash/tests/interactive_zoxide.rs` (the script `zoxide init bash` prints
for the *installed* zoxide, driven through a prompt: the hook records the
directories visited, `z <keyword>` jumps, `z -` comes back — the dev shell
installs `zoxide` for it, and the test reports the skip rather than failing when
it is missing; `programs.baash.zoxide.enable` is the NixOS module's switch for
the same integration) and `crates/baash-repl/tests/editor.rs` (scripted keystrokes
against a fake terminal, including the search states). Direnv needs no test of
its own: `direnv hook bash` prints a `PROMPT_COMMAND` function, and baash runs
`PROMPT_COMMAND` with bash's order and `$?` rules, so the hook works unchanged —
`nix/check-module.nix` approves an `.envrc`, calls the hook and reads the
variable back, and `programs.baash.direnv.enable` is the module's switch.

## 5. Builtin inventory

56 names registered in `baash-runtime`; 22 have a registry body, and several
more are the executor's. Eight are missing outright: `times`, `ulimit`,
`umask`, `dirs`, `enable`, `let`, `popd`, `pushd`. Four more (`[`, `printf`,
`pwd`, `test`) are intentionally exec-able.

* special (15): all but `times` are implemented.
* intrinsic (15): only `ulimit` and `umask` are missing; `fc` is not registered
  at all (it edited a file that no longer exists).
* regular (7): `false` and `true` in-process; `echo` is the VM's body; `[`,
  `printf`, `pwd`, `test` fall through to `PATH` by design.
* extension (18): missing `dirs`, `enable`, `let`, `popd`, `pushd`; `history`
  landed here.

`fg`, `bg` and `disown` are still registered and still VM-backed, but their
only behaviour is the `BAASH-E0302` capability rejection; `jobs` is VM-backed
too and answers an empty table with success. They are counted as "implemented"
above because the name resolves and the behaviour is deliberate, not because job
control exists.

Note the ownership rule that keeps this honest: the VM's table is consulted
only when the registry entry has no body, so filling in a runtime body silently
retires the VM one instead of shadowing it.

## 6. Conformance backlog

Not the priority any more, but it is the measured map of misbehaviour. Last
triage (before the nameref wave; regenerate before use): `var-ref` 25,
`errexit-osh` 23, `vars-special` 22, `builtin-umask` 21, `builtin-printf` 19,
`sh-options` 19, `builtin-trap-bash` 19, `builtin-process` 18, `trap-err` 16,
`xtrace` 16, `globignore` 16, `builtin-dirs` 16, `var-op-slice` 15.

Known parser gaps: a subscript containing `$(…)` or `$((…))`; rejection with
status 2 of malformed subscripts. Known diagnostic gap: sparse-array messages
need the Oils caret format.

**The suite is blind to interactive behaviour.** Job control is covered only by
`spec/oils/stateful/job_control.py`, a Python pty harness that `baash-spec` does
not run, and prompt/editing behaviour is not covered at all. So the conformance
numbers will not move when interactive work lands: the evidence for that work
has to be PTY tests, and their absence is not a pass.

## 7. Decisions already made

Do not re-litigate these without a reason; several were expensive.

* **Bytes, never `String`**, for anything the shell can hold or print.
* **`baash-sys` is the only crate with `unsafe`**; everything else is
  `#![forbid(unsafe_code)]`. There is no fork gate: the shell does not fork.
  Inside it, every block
  carries a `// SAFETY:` comment and `clippy::undocumented_unsafe_blocks` is
  denied, so the invariant is enforced rather than remembered. Leaf syscalls
  prefer `rustix` over hand-written `libc` bindings: it already owns the
  `io-safety` shape, the `Errno` type and the per-architecture layouts. What
  stays raw is what no crate expresses with the shell's semantics —
  `posix_spawn` with file actions and `sigdefault`/`sigmask`, `execve`,
  target-number `dup2`, `trap` dispositions, and `regcomp`.
* **One superset grammar + post-parse gating.** No profile-dependent parsing;
  portability is a linter over one AST.
* **Ambiguity budget, three tiers:** lexical ties go to bash; the parser uses
  bounded lookahead; runtime ties are settled by bash behaviour, and by
  measuring bash 5.3.20 rather than reasoning about it. That rule found
  `pipefail` and the `[[ =~ ]]` right-hand rule.
* **Regex is POSIX leftmost-longest, with two engines** (`baash-sys::regex`),
  never the `regex` crate: `[[ abcd =~ (ab|abcd) ]]` must yield `abcd`. The
  platform `regcomp` is the default where it exists (it is what bash links);
  MinRX is the portable engine and the only one on Windows. `--regex-engine`
  (or `BAASH_REGEX_ENGINE`) chooses, and the interpreter memoises the last
  compiled pattern, because `=~` recompiled per evaluation and that was the
  dominant cost (`docs/performance.md`).
* **`[[ =~ ]]` RHS**: expand the word, then re-escape only the metacharacters
  that were *quoted*. That single rule explains every observed case.
* **Locale is opt-in from the binary** (`shell.detect_locale()`), never from
  `Interp::new`, so unit tests stay deterministic; the spec harness forces
  `LC_ALL=C`. `utf8: false` *is* the C locale in `baash-pattern`.
* **UTF-8 is a pattern/completion flag, not a string type.**
* **Special-builtin consequences follow POSIX §2.8.1** — fatal
  non-interactively. Deliberate exceptions: syntax errors inside `eval`/`source`
  are not fatal.
* **`failglob` fails the command and continues** (`ErrorKind::GlobNoMatch`,
  code 307); `${x:?}` still exits a non-interactive shell.
* **`pipefail`** = rightmost non-zero status, sampled at pipeline start.
* **`declare -p` renders bash's real layout** (`declare -a a=([0]="b" [1]="c")`),
  not a compact form. Chasing the compact form cost 7 regressions.
* **Namerefs**: the cell holds reference text, chains are capped at 16 hops,
  attributes live on the cell, self-reference is rejected, cycles are fatal on
  use.
* **Arrays slice by subscript boundary** (negative offsets from
  `max_index + 1`); positional parameters are one-based with offset 0 = `$0`.
* **Completion ranking is nucleo** (as specified); menu rendering is ours.
* **One execution engine, for now.** The tree-walking evaluator is the shell.
  A bytecode VM stays on the table for later — the crate is named for it — but
  it is not being built alongside.
* **GPL-3.0-or-later, deliberately, not Apache-2.0.** bash's implementation was
  read closely — the parser's ambiguity resolutions, `[[ =~ ]]`, `pipefail`,
  `declare -p`'s layout, the prompt and completion rules all cite its
  behaviour. Work informed that way is not clean-room, and a permissive license
  would be a claim the history does not support. bash is GPLv3-or-later, so the
  project is too: the licenses are also simply incompatible, which makes the
  choice about honesty rather than preference. Third-party work keeps its own
  terms (`THIRD-PARTY.md`).

## 8. Next steps

**The ordering in this section is superseded by [`docs/direction.md`](direction.md).**
The 2026-10-30 pivot replaced "conformance first, then interactive polish" with
five commitments (no `fork`, Windows, interactive-first, shell code on the main
thread, embedded uutils) and a six-wave plan. Read that file, not this list, to
decide what to do next; `docs/roadmap.md` is historical context for the
conformance queue.

Where the waves stand:

* **W1 (delete job control) — this change.** No job table, no `%` specs, no
  process groups/terminal handover, no `WUNTRACED`; the job built-ins report
  `BAASH-E0302`; `set -m` is inert; the baseline is re-recorded at 1982/1927.
* **W3 (compio event loop) — in progress.** Done: the REPL runs inside one
  `compio` runtime (`Runtime::enter`, so individual operations can `block_on`
  without nesting the executor); raw stdin is read after a `PollFd` readiness
  wait instead of a blocking read; the `PATH` completion index is built on a
  worker and installed at the prompt; the prompt's git segment reads
  `.git/HEAD` synchronously and gets its counters from a worker's in-process
  `gix` walk (500 ms minimum interval, coalesced, 2 s deadline, discarded if
  the directory changed). `read -t` keeps `poll(2)` on purpose: no runtime on the `-c` path.
  Measured with `scripts/bench.py` (release): startup 0.47 ms per spawn,
  `$(echo hi)` 7.5 ms per 1000 against bash's 170 ms, `( : )` 4.5 ms against
  149 ms. The scope no longer snapshots the variable store: it journals the
  writes and undoes them (`Vars::begin_scope`), which took `( : )` ×20k from
  102.8 ms to 62.2 ms and `$(echo $n)` ×20k from 162.4 to 112.5 ms
  (`docs/performance.md`, 2026-11-17). Copy-on-write was tried and rejected on
  measurement the same day; `direction.md` §9 has the numbers, and the risk it
  leaves — a write path that forgets to journal — is guarded by a
  `debug_assertions` comparison of the restored store.
* **W2 (no-fork subshells)** is in progress. `( … )` and `$( … )` now run in
  a scope (`crates/baash-vm/src/tree/scope.rs`) instead of a child; conformance is
  unchanged to the case. What is left, in order:
  1. **Pipelines — landed, with three follow-ups.** Externals keep
     `posix_spawn` and still run concurrently;
     the last stage runs in the parent (lastpipe, always on); a non-last stage
     that turns out to be shell code is buffered to an unlinked temp file with
     a 64 MiB cap and a diagnostic, because a pipe would deadlock against our
     own writer. The stage's kind cannot be decided by expanding the command
     word twice — that would run `$( … )`-bearing words twice — so the swap
     happens at the one dispatch site, after resolution: if the stage is not an
     external, descriptor 1 is moved from the pipe to the temp file there.
     Conformance is **+3** (`mapfile` from a pipeline, the two "`shopt -s
     lastpipe` is always on in OSH" cases, and the `ERR`-in-a-pipeline pairs),
     with one known loss: nested backticks. The `ERR` fix was a suppression
     counter: bash fires `ERR` once per *pipeline*, so a stage must not fire it
     at all — `{ false; } | { false; }` used to print twice.
  2. **Rejections — landed.** Shell-code `&` reports `BAASH-E0302`; an external
     command still backgrounds, so `$!`, `wait $!` and `kill` work. `( exec cmd )`
     needed no rejection: the exit request is caught by the scope, so it already
     ends the subshell and not the shell. Cost: 16 Oils background cases
     (built-ins and compound commands in the background, `for … &`, and
     `a && b &`), which the baseline now records. One of them is recoverable
     later: a pipeline whose stages are *all* external could be backgrounded as
     a unit, since nothing needs a second interpreter.
  3. **Deletion — landed.** `fork_shell`, `enter_child`, `fork_gate`/`threadgate.rs`,
     `spawn_forked` (dead once nothing forks), and the completion-time external
     capture becomes spawn-and-read. Then re-measure and re-record the baseline.
  Job control is no longer in its way.

* **W4 (Windows) — in progress.** `baash-sys` has a CRT-backed backend
  (`Fd(c_int)`, `CreateProcess` through `std::process::Command`,
  `TerminateProcess` for signals, explicit refusals for what Windows lacks),
  `baash-lang`'s prompt helpers are portable, and deleting the history file took
  the last unix-only code out of `baash-runtime`. `baash-sys`, `baash-lang`,
  `baash-history` (with SQLite's amalgamation compiled in),
  `baash-runtime`, `baash-vm`, `baash-repl` and `baash` itself
  cross-compile to `x86_64-pc-windows-gnu`. `baash.exe -c 'echo hi'` runs under
  Wine, and so does a script with `$( … )`, `for`, `if`, a function, `case`,
  arithmetic, brace expansion and `while`. What is left: the standard utilities
  are exec-able by design and a Windows `PATH` has none (`printf`, `[`, `cat`
  report "not implemented" there — the embedded-uutils wave), ConPTY for the
  interactive editor, and PATHEXT-based command resolution.

  The utility fallback has landed: `crates/baash-utils` embeds 41 coreutils,
  `clear` and the five that have to own a process (`awk`, `grep`, `sed`, `find`,
  `xargs`; §6.2 of `portability.md` explains the measurement that put them in a
  child, and `awk` is awk-rs rather than uutils) —
  the file, text, date and checksum utilities a script reaches for, listed in
  `portability.md` §6 — plus `clear`, which is ncurses' and had to be written
  here, and the shell answers `printf`, `test`/`[`, `echo`, `pwd`, `true`,
  `false` and `kill` itself. The `builtin-utils` feature is opt-in on Linux and
  forced on for Windows, and the executor consults the table only after `PATH`
  resolution fails (external utilities still win). Verified under Wine end to
  end. Cost: 11.56 → 25.15 MiB of release binary and 126 → 243 crates in that
  crate's tree, most of it `cp`/`mv`/`sort`/`date`; Linux release is thin LTO with
  16 codegen units (44 s), while `profile.windows` (fat LTO, one unit,
  stripped, 18.99 MiB with the current set) is built by CI so the local loop stays fast. Each
  embedded utility runs on its own worker thread, because uutils' message
  catalog is thread-local and single-utility: warm dispatch is 3.7 µs, and a
  utility's first call costs 57–191 µs (thread plus catalog); `clear` runs on
  the caller's thread, since it has no catalog. The exe is a nix
  derivation (`packages.<system>.windows`): `cargo zigbuild` against a
  rust-overlay toolchain that carries the target's std, and
  `llvmPackages.clang` because the resource compiler that stamps the exe's icon
  preprocesses its script. Nothing about it is improvised in CI any more.
  `$PPID` is the one identity variable Windows cannot answer, so it is left
  unset there rather than zero (`parent_pid() -> Option<u32>`).

## 9. Open questions

* **Startup files are the shell's defaults, then the user's — decided.** Two
  layers, in that order, because a shell that ships no defaults leaves every
  user to rediscover coloured `ls`, and a shell that only has defaults cannot
  be tuned. The first layer is `config/config.sh` compiled into the binary (a
  distributor replaces it with `$XDG_CONFIG_DIRS/baash/config.sh`), the second
  is `$XDG_CONFIG_HOME/baash/config.sh` (`~/.config/baash/config.sh`) or, when
  that does not exist, `~/.bashrc`; `--rcfile` and `--norc` still win. Every
  layer is optional and a missing file is not an error. The user file's name is
  `config.sh` rather than `baashrc`: it is a shell script, so it gets a script's
  extension (every editor highlights it) and no `rc` suffix borrowed from bash.
  A `~/.bashrc` full of `bind`/`complete -D`/`PROMPT_COMMAND` half-applies, so a
  user who wants a baash-specific file gets one without renaming the bash file,
  and it lives where the platform keeps configuration rather than as a dotfile
  in `$HOME`. `baash_sys::dirs` resolves all three bases for Unix (XDG) and
  Windows (roaming and local profiles), and follows the specification's rule
  that a relative `XDG_*` path is the same as an unset one.
* **History is a database, not a file — decided.** A line-oriented `HISTFILE`
  cannot record when a command ran, where, or with what status, and two shells
  sharing one rewrite each other's content. `baash-history` keeps
  `commands(id, session, seq, text, cwd, started_at, duration_ms, status)` in
  an embedded SQLite database (`$XDG_DATA_HOME/baash/history.db`, i.e.
  `~/.local/share/baash/history.db`; `%LOCALAPPDATA%\baash\history.db` on
  Windows), opens it only for the terminal REPL, and
  treats an empty `BAASH_HISTORY_DB` as "no persistence". WAL plus a busy timeout
  is what lets two shells share the file, and both are SQLite's own behaviour
  on every platform: a write that lands while another shell is writing waits
  instead of failing. A database that cannot be opened
  is reported once and the shell runs with an in-memory ring. Verified: two
  `Store`s on one file see each other's rows, and a non-terminal `-i` (piped
  stdin, `-c`) opens nothing, so the conformance run never touches the user's
  data directory.
* **The prompt is rendered by the shell, not the editor — decided.** Only the
  shell has the variable table (`PS1` must come from there; the environment is
  a startup snapshot) and only the shell can run `$(…)` for `promptvars`. So
  `baash_repl::Prompt` holds *rendered* `ExpandedPrompt`s and the binary calls
  `Editor::set_prompt` before every line. The editor stayed free of `PS1`
  knowledge, which is why an rc-file prompt, a prompt changed at run time and
  an exported prompt all take effect identically. `baash-lang` keeps the single
  expander shared with `${x@P}`; the second pass now runs `$(…)`, `$((…))`
  and backticks for both callers (bash does this for `@P` too; measured)
  instead of copying them through.
* **`\[`/`\]` spans are part of the API, not the renderer's guess.** The
  second pass returns `ExpandedPrompt` and recomputes the non-printing ranges
  over its output, so a coloured prompt containing a variable keeps its width
  bookkeeping. The renderer additionally ignores ANSI CSI sequences as a
  fallback for a user who forgets the markers; that fallback is not a
  substitute for the spans (a control byte inside `\[…\]` is invisible to
  it).
* **An interactive shell starts with bash's prompt variables.** `PS1` is
  `\s-\v\$ ` and `PS2` is `> `, as unexported shell variables, set before
  the environment and the startup file can replace them. That is what bash
  does (`declare -p PS1` in `bash -i`), it makes `$PS1`/`${PS1@P}` agree, and
  it is what the `default PS1` conformance case measures. `unset PS1` is an
  empty prompt, as in bash. `\s` stays `baash`, so the case that greps for
  `bash|osh` still fails.
* **`\!` and `\#` are two different counters.** `\!` is the history ring's
  next number for the prompt (the line is not recorded yet) and its last
  number for `${x@P}` (the line is recorded); `\#` is a `ShellState` counter
  the *interactive loop* advances per line, because the evaluator sees whole
  chunks and cannot tell a REPL line from a script. Both prompt and `@P`
  report `counter + 1`, which is bash's measured rule.
* **`PROMPT_COMMAND` runs in the shell, with its stdout captured.** Running it
  in a subshell to capture output would lose `PS1=…` assignments, so the shell
  runs it in-process with fd 1 pointed at a seekable temporary file and
  re-emits the bytes, adding a newline if the output did not end with one.
  That guarantees the editor's column model (bash leaves the prompt on the
  partial line instead) and cannot deadlock the way a pipe would. `$?` is
  saved and restored. Two deviations are recorded under §4's prompt
  limitations: `set -e` on a failing `PROMPT_COMMAND`, and stderr/stdout
  interleaving.
* **A stale inherited `PWD` is replaced at startup.** `PWD` is checked by
  device and inode against the process's directory and replaced when it does
  not name it (bash does the same silently); a valid logical path through a
  symlink is kept. Without this, `\w`, `$PWD` and `cd ..` could all be wrong
  in an environment built by `su` or a wrapper.
* **Completion is refreshed as snapshots, not rebuilt per line — decided.**
  The editor borrows the engine once, so every source the completer can read is
  behind a `set_…(&self)` seam and `refresh_prompt` replaces it: `PATH`, `PWD`,
  `HOME`, variable/function/alias names, the history ring and a clone of the
  `complete` registry. `PROMPT_COMMAND` has already run and the ring is in the
  shell at that point, so a rule defined on the previous line is live on the
  next Tab. A per-line engine would have been simpler but would also rebuild the
  `PATH` index and the `nucleo` matcher on every keystroke's worth of typing.
* **`complete -F` is a per-read handoff.** The editor still borrows the engine
  once (the per-keystroke `PATH` index and matcher are not rebuilt), but the
  `-F` half needs the interpreter, so `read_line_with_shell` carries a
  `ShellCompletion` hook for one read: `ShellCompleter` sets `COMP_*`, runs the
  function with its output captured, reads `COMPREPLY` and the `compopt`
  options, and the engine turns the replies into a menu. A rule whose function
  is missing or fails leaves the ordinary completion in place, so a broken
  `.bashrc` cannot make Tab worse. `-C`/`-G` remain absent for the same reasons
  they always were.
* **`-W` word lists are split, not expanded.** Expansion is shell code; doing it
  in `refresh_prompt` would run a `$(…)` in a word list on every prompt, and
  the completer cannot run it at Tab. Literal lists (the common case) are exact.
* **The fuzzy matcher is nucleo's greedy path.** The optimal path in
  `nucleo-matcher` 0.3.1 panics on ordinary ASCII subsequences (`HOSTNAME` ←
  `HOM`, which variable completion now produces); greedy is `O(n)` and the tier
  rules still decide the product behaviour.
* **`cd`-style directory completion is a `complete` rule, not a special case.**
  `cd`/`pushd`/`popd`/`rmdir`/`mkdir` get `-A directory -o default`, so
  `cd $HO<TAB>` falls back to the variable provider and no provider carries a
  per-command conditional.
* **History expansion — measured, not assumed.** bash 5.3.20 stores the
  *expanded* line in the ring (`!!` raises the previous command's text, quick
  substitution its rewritten text, and `:p` its expansion), a failed event is
  not stored, and the expanded line is echoed to stderr before it runs. A
  `-c` string is never expanded, even with `-i -H`; a piped `-i` shell is
  line-at-a-time and does expand, which is why that path now runs the reader
  loop rather than the whole input as one chunk. `set +o history` disables
  expansion as well as recording, so both options gate it. `histverify`
  reloads the expanded line into the editor without re-running
  `PROMPT_COMMAND`; bash has no `!{…}` event form (`!{echo}` is an event named
  `{echo}` and reports "event not found"), so none was invented. Two bash
  quirks are deliberately reproduced because they are observable: the
  pre-scan only lets a backslash hide a following `'` or `!` (so `echo \!!`
  at end of line stays literal while `echo \!!x` expands), and quote state
  spans `PS2` lines (a `!` inside a continuing single-quoted string stays
  literal). `fc`'s editor form is still deferred.
* **`set -o vi`** exists in the option table but has no editor behind it.
* **Bytecode VM.** Deferred, not scheduled (`docs/direction.md` §2). The type
  sketch that used to sit in `baash-compile` is deleted, and the two contradictions
  `DESIGN.md` §5 carried are resolved in it: chunks are `Vec<Op>`, and handlers
  are a static table rather than push/pop opcodes.
* **GitLab remote** does not exist; CI is written but has never run.

## 10. Conventions

* Merge protocol: rebase the wave branch in its worktree, `git merge --ff-only`,
  run the whole gate, re-record the baseline, remove the worktree and branch.
* Agents get a crate-level brief, no new dependencies (workspace-level leaves
  are allowed, e.g. `baash-pattern` from `baash-runtime`), no edits outside the
  crates they own, `#![forbid(unsafe_code)]`, and
  `Co-authored-by: DeepSeek-V4.1-Flash <noreply@deepseek.com>` in every commit.
* `docs/contracts.md` is the landed-API record per crate; update it in the same
  commit as the code that changes an interface.
* Every merged wave must leave: gate green, test count recorded, baseline
  re-recorded, and the triage regenerated if conformance moved.
