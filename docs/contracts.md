# Cross-crate contracts

Written as crates land. The failure mode this file exists to prevent: an agent
documents a contract in its branch report, the next agent never sees it, and the
two assumptions quietly disagree six weeks later.

Each section is owned by the producing crate. If you are implementing a consumer
(`baash-vm`, `baash-repl`, `baash-tools`, `baash-bench`) read the relevant sections before you start,
and treat every item here as a fact about the API you are calling.

Status: everything except the tooling has landed: `baash-diag`, `baash-sys`,
`baash-runtime`, `baash-lang`, `baash-syntax`, `baash-complete`, the `baash-vm`
tree-walking executor and the `baash-repl` editor.

---

## baash-diag

Renderers take `&Diagnostic` + `&SourceFile`; nothing borrows a parse arena, so
a diagnostic can be rendered long after the chunk that produced it is gone.

| renderer | use |
|---|---|
| `render_compact` | interactive: ≤ 3 lines, two-space indent, no box drawing |
| `render_report` | `-n`, lint, fmt: gutter, context, secondary labels, `help:` |
| `render_json` | editors and machine consumers; hand-written, stable key order |
| `render_line` / `render_line_with_help` | one greppable line; never ANSI |
| `fancy::render_fancy` | miette narratable report, behind the `fancy` feature |

- No renderer emits ANSI. Colour is the terminal layer's problem.
- Byte → display: **one cell per invalid byte** (`U+FFFD` for display), so byte
  offsets and columns stay in step. `TAB_WIDTH = 4`, `CONTEXT_LINES = 3`,
  `MAX_DIAGNOSTICS = 32`.
- `render_line` flattens newlines, tabs and control characters (including ESC), so
  a hostile filename cannot break the line format.
- The IR has no `Fix` yet, so no renderer produces a machine-applicable fix.
- `fancy` is off by default. `NarratableReportHandler` is used because miette
  7.6 gates `GraphicalReportHandler` behind `fancy-base`; the adapter is
  handler-agnostic, so enabling graphical output is one construction line.

---

## baash-sys

**Forking is gone, so threads are unconstrained.** There is no `fork_gate()`:
the server-side runs subshells, `$( … )` and pipeline stages in process
(`docs/direction.md` §2), and `posix_spawn` never needed a gate because it shares
the address space. The only remaining `fork` in the workspace is
`baash_sys::fork_child_status`, test scaffolding the pty harness uses to start a
shell in a child; it is documented as such and nothing in the shell calls it.

**Spawn plans carry no environment and no search.** `SpawnPlan::new` takes an
already-resolved program path and the full argv *including* `argv[0]`, and
starts with an **empty** `envp` (POSIX semantics). The runtime must push
exported `NAME=value` entries. There is no `posix_spawnp`, no `PATH` lookup and
no shebang handling here — those are VM policy.

**Signal state must be set on every plan.** Set `plan.sigmask =
Some(SignalSet::empty())` and populate `reset_signals` from trap state: `exec`
resets caught signals to default, but a signal set to `SIG_IGN` stays ignored, so
a `trap '' INT` leaks a Ctrl-C-proof child unless the plan says otherwise.

**Exec failures are `io::Error` in the parent, not a child status.**
`ENOENT`/`EACCES`/`ENOEXEC` come back as errors; map them to 127/126 rather than
inspecting the child's exit status. The report pipe makes this reliable: EOF on
the read end means `exec` succeeded.

**`SIGCHLD` is a wakeup hint, not an event.** Until `wait_any_nohang` returns
`None`, there may be more children to reap.

**A caller that owns exactly one child uses the per-pid forms.**
`wait_pid_nohang(pid)` returns `Ok(None)` while that child runs, `Child::try_wait`
wraps it, and `Child::kill` sends `SIGKILL` (`TerminateProcess` on Windows).
`wait_any_nohang` is the event-loop form and must not be used for a child whose
status belongs to a caller: it reaps whatever is ready, not the pid asked about.
The runtime carapace lookup owns one child and uses this pair to poll without
blocking and to abandon a lookup on a keystroke.

**There is no terminal handover.** The job-control wave's `tcsetpgrp` wrappers,
per-job process groups and `WUNTRACED` wait forms are gone. The shell and its
children share one process group, which is why `Ctrl-Z` stops the shell too.

**Process-group placement remains a spawn capability, unused by the shell.**
`ProcessGroup::SetPgid { pgroup: 0 }` creates a group led by the child;
`pgroup: leader` joins an existing one. `spawn` implements it, but `baash-vm`
never sets it: there is no job control to maintain groups for. `SIGTTOU`,
`SIGTTIN`, `SIGTSTP`, `SIGCONT`, `SIGSTOP` and `SIGCHLD` are still re-exported
next to `SIGINT`/`SIGQUIT`.

**`become_session_leader(fd)` is the pty-test helper**: `setsid` + `TIOCSCTTY`
in a forked child, so a test can give its shell a real controlling terminal and
`Ctrl-C` reaches the foreground group. It is not used by the shell itself (an
interactive shell already has one).

Linux-only: `SignalFd` (elsewhere `new`/`read` return `Unsupported` and
`as_raw_fd()` is `-1`), `memfd_create`, `O_TMPFILE`, and `ptsname`'s non-thread-
safe static buffer on the non-Linux `open_pty` path. Everything else is generic
POSIX.

**New in this wave, all thin and all unsafe-free at the API:** `lseek` (plus
`fd::seek`) is how `read` rewinds the bytes it buffered but did not consume, and
`ESPIPE` is how it discovers that a descriptor is a pipe — on Windows the handle
type decides (`GetFileType`), because the CRT answers 0 to a zero-offset query
on a pipe and takes the C `long` for 64 bits if asked through `_lseek`;
`NoEcho` is `read -s`
(echo off, canonical mode and signal generation kept); `Disposition` /
`set_disposition` / `ignore_signals` are the two places the shell changes a
signal *action* rather than blocking it (`trap '' SIG` is `SIG_IGN`, which
children inherit across `exec`, and `SIGINT`/`SIGQUIT` are ignored while the
shell waits for a foreground child); `replace_signal_mask` is the permanent form
of `SignalSet::set`, for a forked child that must not inherit the shell's
blocked traps. `SIGALRM`, `SIGTERM`, `SIGINT`, `SIGQUIT` and `ECHILD` are
re-exported so `baash-vm` needs no `libc`.

**`SignalSet` is a `u64` bitmask, not a `sigset_t`.** Linux numbers signals 1 to
64, so membership is a shift, iteration a bit scan and equality one compare; the
`sigset_t` that `sigprocmask`, `signalfd` and `posix_spawn` want is built only at
those calls (crate-private `to_libc`). It used to wrap `sigset_t` and ask
`sigismember` everything, which cost 64 libc calls per iteration and up to 128
per comparison — 10% of a subshell's CPU once the scope stopped copying the
variable store (`docs/performance.md`). `current()` is the one place that still
reads a mask through libc, once per mask change; numbers outside 1..=64 are
ignored rather than an error, because they are not signals this process can
block and every caller is a loop that would otherwise special-case them.

**`notify::Notifier` is a wake-up pipe, not an event queue.** The prompt's git
counters come from a worker, and a finished `spawn_blocking` task is not
something a poll can see: without a descriptor of its own, a landed refresh only
went up at the editor's one-second backstop. `Notifier` is the pipe pair that
fixes that — `notify()` from the worker, `as_fd()`/`reader()` for the reactor,
`drain()` before waiting again. Both ends are `O_NONBLOCK | O_CLOEXEC`, a
failed write is not an error (the pipe being full already means "wake up"), and
the bytes coalesce: what is signalled is *state*, so a reader that missed a
count still sees the current one. Unix only, like `fd`; the consumer is the
Linux live prompt.

**`Flavour::host_device` is where a shell path becomes a device name.**
`/dev/null` is a POSIX path and a Windows device (`NUL`). The mapping is a
value beside the rest of the path grammar (`baash_sys::paths`), so it is
testable on Linux, and `open_cloexec` applies it on Windows — the one place a
redirection's path becomes a Windows object. Only the exact spelling is
renamed: `./dev/null` and `dev/null` stay ordinary files, so a script that
means one can still say it.

**`exec(plan) -> io::Error` replaces the process in place** and returns only on
failure. The caveat is inherent to exec ordering: by the time `execve` fails,
the plan's file actions, signal mask, `reset_signals` and process group have
all been applied. The image is intact, but the *environment* is not — so the
only sound response is to report 127/126 and exit. A caller that wanted to
continue after a failed `exec` (bash does) would have to restore descriptors and
signal dispositions itself. Also: keep the owned fds referenced by
`FdAction::Dup2 { from }` alive across the call, or the actions fail `EBADF`.

**`program` answers "which file does this command name name?"** A name is a
name: `code` is not a file until this platform says which one it is.
`program::suffixes(flavour, pathext)` is the suffix list to search (POSIX has
none; Windows uses `PATHEXT`, and an unset *or empty* value means
`program::DEFAULT_PATHEXT`, which is what `cmd.exe` does); `program::candidates`
is the ordered list of files a name may name; `program::first` is that list
filtered by the caller's `exists` test — the VM passes its own `executable`, so
the rule for "which file" and the rule for "may it run" cannot drift. The order
matters and is the Windows one (`docs/portability.md` §9): the suffixes in
`PATHEXT`'s order first, a name that already ends in a known suffix as written,
and the literal file only for a name spelled as a path (last). `is_batch_script`
and `interpreter_line` are the second half: a `.cmd`/`.bat` is text for
`cmd.exe`, and `interpreter_line` builds the `/s`-shaped line (outer quote pair,
every token quoted, C-runtime backslash rules) that `spawn` hands to
`%ComSpec%`. The whole module takes a `Flavour` and an `exists` predicate
instead of touching the file system, so the Windows order and the quoting are
tested on Linux; `spawn` applies them on Windows only.

Terminal code is now tested on a real pty. `open_pty` opens the slave
`O_NOCTTY` so a test can never steal the harness's controlling terminal; the
tests install a known canonical `termios` state first, assert every flag raw
mode clears, and assert full restoration on `Drop`. `set_window_size_fd` states
the geometry a layout test asserts about: a pty starts at zero columns, which
`window_size_fd` reads as "not a terminal", and the prompt a test measures can
be longer than the narrow default the editor then falls back to.

**`Tty` is the screen a program owns, and it is not standard input.** One
object per platform — `/dev/tty` plus `RawMode` on Unix, `Console` plus
`ConsoleMode` on Windows — that opens the controlling terminal, holds it in raw
mode until dropped, and reads and writes bytes with a deadline
(`Ok(None)` = nothing arrived, `Ok(Some(0))` = the terminal is gone). The
deadline is what lets a full-screen program notice a resize while idle, and what
makes a bare `Esc` distinguishable from the start of a sequence that never
arrives. The split matters: `ls | baashzf` must paint on the terminal while its
stdout is a pipe, which is why this opens the terminal rather than descriptor 0.

**`screen::clear(bytes)` owns the platform half of blanking a terminal.** On
Unix that is a write to standard output and a flush: a terminal is a byte
stream, so the sequence *is* the operation. On Windows it is
`console::write_escapes`, because a console renders `CSI` sequences only when
the process set `ENABLE_VIRTUAL_TERMINAL_PROCESSING` on the handle — the line
editor does that for the prompt, but `baash -c 'clear'` runs with the console's
own mode, where the bytes would appear literally. That function sets the bit,
writes through `WriteConsoleW` (the same chunked UTF-16 path `Console::write`
uses), and puts the mode back; the mode change is not left behind, because
clearing the screen is not a reason to hand the next writer a console that
interprets escapes. Standard output that is not a console takes the plain-write
path on both platforms, which is what ncurses' `clear` does as well
(`clear > file` records the sequence). The caller chooses the bytes: `baash-utils`
owns `-x`, `TERM=dumb` and the ECMA-48 shapes.

**`parent_pid()` answers `Option<u32>`, and `None` means "not known here".**
Unix always answers (zero included: `getppid` reporting no parent is what an
isolated PID namespace looks like, and bash shows `PPID=0` there). Windows has
no `getppid`, so it says `None` and `baash-vm` leaves `$PPID` *unset* rather
than filling in a plausible number — `UID`/`EUID` already behave that way
where the platform cannot answer.

---

## baash-runtime

**`ShellHost` is the VM's obligation.** It now *requires* `state()`,
`run_source()`, `write_out()` and `write_err()`; `is_interactive()` and
`diagnose()` have defaults. `state()` hands out `ShellState`, whose main pieces are `opts`, `vars`
and `history`.

**The per-command sequence is fixed, and the order matters:**

```
resolve the command's tier
→ Vars::apply_prefix_assignments(assigns, tier)
→ run the builtin (BuiltinDef::run(host, argv))
→ Vars::finish_prefix_assignments()
→ host.state().take_error() → consequence(error, interactive)
→ check take_exit_request()
```

Skipping `finish_prefix_assignments` leaks a temporary local frame into every
later command; running it before the builtin makes `FOO=1 export FOO` behave as
if the assignment were discarded.

**A scope journals the variable store; it does not copy it.** `Vars::begin_scope`
starts recording and returns a `SavedScope`; `Vars::end_scope` replays the
records backwards and restores the scalars it snapshotted (positional
parameters, `$0`, `$?`, `$$`, `$!`, the `getopt` cursor). A write records what
the name held, or that it did not exist; `unset` records the slot it came from,
because a name put back must go back **where it was** — `env` order is the
table's order, and a subshell must not shuffle its parent's. The frame stack is
truncated to the depth at open, and a write to an existing frame local restores
that cell, so a body cannot leak a change into an enclosing function's `local`.
There is deliberately no "clone for a subshell" entry point: copying the store
was 15% of a substitution loop (`docs/performance.md`), and `debug_assertions`
builds compare the restored store (`Vars: PartialEq`) so a write path that
forgets to record fails a test instead of leaking state.

**Prefix assignments persist for special built-ins in both profiles.** POSIX
requires it; bash (non-posix) drops them and `bash --posix` persists them. We
follow POSIX unconditionally — a deliberate deviation recorded in DESIGN §3.3
Tier C.

**`VarValue::Indexed` is sparse, keyed by `i64`.** An ordered
`BTreeMap<i64, Vec<u8>>`, not a `Vec`: `a[100]=x` costs one entry, and
`unset 'a[0]'` leaves a hole that iteration skips. The key is `i64` even though
subscripts are non-negative after resolution, because bash subscripts are
machine integers (the suite exercises `a[0x7FFFFFFFFFFFFFFF]`). Reading it is
`Vars::element_indexed`/`element_assoc`; writing is `set_indexed`/`set_assoc`
or `append_indexed`/`append_assoc`; `unset_element_indexed`/`unset_element_assoc`
remove one element. `VarValue::Assoc` is a `baash_lang::AssocArray`: the
pairs in insertion order plus a hash index, so neither `set_assoc` nor
`element_assoc` scans the other keys. That order is *this shell's* promise, not
bash's — bash leaves an associative array's order to its hash table, measured
on 5.3.20 as `four two three one` for a table inserted `one two three four` —
and it is what makes `${a[@]}`, `unset` and a round trip through `set_assoc`
deterministic; on top of it `declare -p` sorts by key. A new key joins the
end, an existing one keeps its position, and `unset` keeps the order of the
rest, which is why removal is O(n): keeping the order means shifting, where
bash's unordered table can swap. A scalar converts to either shape with the
old value at element/key zero — a scalar assignment to an associative array
writes key `0` and keeps the others; indexed↔associative conversion is
`Error::ArrayShapeMismatch` (bash refuses it).

**Array element removal needs word work, so the VM supplies it.** `unset
'a[$i]'` re-parses its operand as an assignment word, which is expansion, not
state. `ShellHost::unset_array_element(&mut self, operand) -> Option<Status>`
is the seam: the default returns `None` and `unset` keeps its "not implemented"
diagnostic; the VM expands the subscript and calls back into the store.

**The call-stack arrays are derived, not stored.** `FUNCNAME`, `BASH_SOURCE`
and `BASH_LINENO` are not entries in the variable table: the VM answers them
from its call stack when they are read, because republishing all three on every
call and return was 55% of a call's instructions (`docs/performance.md`). Two
`ShellHost` methods are the seam, and both default to "not mine":

* `derived_variables(&self) -> Vec<(Vec<u8>, Var)>` — the rows, built on demand,
  for the listings that walk the table (`set`, `declare -p`, `compgen -v`).
* `unset_derived_variable(&mut self, name) -> bool` — `unset` asks before
  touching the table; one-way, because bash never restores the special.

A derived name is refused by every assignment shape (bash drops it silently),
and `${FUNCNAME[@]}` reaches it through `baash_lang::Vars::array`, not through
`Vars::value`.

**`$@` and `$*` are not here.** `special_scalar` returns `None` for them because
they are multi-field; expansion reads `positional().argv` and applies the
quoting rules itself.

**Integer attributes store raw bytes.** Arithmetic evaluation happens in
`baash-lang`/the VM *before* `assign`; the store does not parse numbers.

**Construct `Opts` from the presets** (`Opts::POSIX`, `Opts::BASH`, `Default`).
It carries 73 flags now; an exhaustive struct literal outside this crate will
break on the next flag.

**`Opts::set_flag` is the only write path.** `SHELLOPTS`, `BASHOPTS` and `$-` are
derived from the table, and the shell rebuilds them when `Opts::rev` moves: a
`u64` that `set_flag` bumps only when a flag actually changes, drawn from one
process-wide counter so that no two changes ever share a number — a scope clones
the bundle, bumps the clone, and restores the parent's number when it closes, so
a per-bundle `+ 1` would repeat. A field assigned directly changes an option
without moving the revision, leaves the three derived values stale, and compiles;
`debug_assertions` builds compare a two-word mask of the flags the revision was
rendered from (`Opts::mask`) with the live table and fail loudly instead. The
revision is not part of equality: `Opts` compares its flags, so two bundles with
the same flags are equal however they got there.

**`ShellState::command_number` is `\#`, and the REPL advances it.**
`begin_command()` increments it when the interactive loop hands a line to the
interpreter; the prompt for the line about to be typed and `${x@P}` inside a
running line both report `command_number + 1`, which is bash's
`current_command_number` rule measured on 5.3.20 (prompt `\#=2` for a line
whose `${PS1@P}` says `3`). The evaluator does not touch it: it sees whole
chunks and cannot tell a REPL line from a script, so a non-interactive run
never advances the counter.

**History is one ring, and the database is behind it.** `ShellState::history`
is a `baash_history::History`: numbered entries, Up/Down navigation, ghost-text
suggestions. `baash_history::Store` is SQLite (bundled, through `sqlx`) on its
own thread; the ring queues a write when a line is submitted and an update when
it finishes (`$?` and wall time), so nothing on the keystroke path waits for a
disk. The interactive loop swaps the ring in and out of the editor around each
command (`baash-repl` depends on this crate for the *type*), so the built-in and
Up/Down navigate the same entries.

The async stays inside that thread. `sqlx` has no synchronous API and no compio
backend, so `Store` builds a current-thread `tokio` runtime in the worker, runs
the pool and the request queue on it, and answers its callers over ordinary
`std` channels; the queue is FIFO and drained before the thread exits, which is
what makes the database see operations in the order they were typed and what
puts the last command's row on disk. Nothing outside `store.rs` names `tokio`,
and the shell keeps compio for the terminal.

Numbers are the database's row ids: global, assigned at insert, and never
reused. The ring is seeded with the newest 1000 rows of every session,
`history` prints the ids, and `!12` resolves to the row with id 12 in any shell.
Trimming leaves numbers alone, deleting leaves a gap, and nothing renumbers.

Deletion is a tombstone. `commands.id` is a plain `INTEGER PRIMARY KEY`, so
SQLite hands out `max(id) + 1`; a real `DELETE` of the newest row would give its
number to the next insert, and a number must never name a different command.
`-d` and `-c` therefore set `deleted`, reads filter it, and startup prunes hidden
rows *below* the newest id, which cannot shrink the maximum and so cannot cause
reuse. SQLite's `AUTOINCREMENT` would keep a high-water mark in `sqlite_sequence`
and make a real `DELETE` safe; the invariant is carried by the rows themselves
instead, so it survives the side table being lost to a copy or a repair. The
insert is the one write the shell waits for — the id it returns *is* the number
the line will be shown with — and it uses `RETURNING id` rather than
`last_insert_rowid()`, because a pooled connection is not guaranteed to be the
same one a moment later. `finish` is fire-and-forget.

That round trip costs 24.9 µs p50 and 72.3 µs max in a release build, which is
the price of two thread hand-offs rather than of the SQL: `sqlx` hands each
statement to its connection thread and wakes the task to collect the answer.
The numbers for both engines, and why the debug build is the same as the release
one here, are in `docs/performance.md`.

There is no history file, and there is no `sync_history`: `HISTFILE`,
`HISTSIZE`, `HISTFILESIZE`, `HISTCONTROL`, `HISTIGNORE`, `HISTTIMEFORMAT`,
`history -a/-n/-r/-w/-p/-s` and `fc` are deleted rather than emulated. The
`histappend` shopt is the exception: it is in the `shopt` table and sets its
own flag, and nothing reads it — the database gains a row per command, so there
is no exit-time rewrite for it to choose between, and a distribution's
`.bashrc` sets it (Ubuntu's does), which is not worth a diagnostic on every
start. `History::push` records every non-blank line; `remove_current`
deletes the row again when history expansion replaces the typed line. `history
-c` empties the ring and deletes only *this session's* rows: the rest of the
table is the history, and it is back in the seed at the next start. A database
that cannot be opened is reported once and the shell keeps an in-memory ring,
because losing recall is better than refusing to start.

**Builtin tiers are exact and load-bearing** (DESIGN §2): 15 special, 15
intrinsic, 7 regular, 18 bash extensions and `baashzf` (this shell's own, at
`Tier::Extension` so a function or a `PATH` command wins). `fc` is not registered at all: it
edited a history file that no longer exists. `printf`, `test`, `[`, `echo`,
`pwd`, `true` and `false` are regular, deliberately *not* intrinsic, because the
standard requires them to remain exec-able. Search order comes from
`Tier::search_priority`.

**Traps are state, and the table lives here.** `ShellState::traps` is a
`TrapTable` keyed by `TrapKey` (`Exit`, `Signal(i32)`, `Err`, `Debug`,
`Return`) with `TrapAction::{Command(Vec<u8>), Ignore}`. It parses and renders
signal specifications (`signal_number`, `signal_short_name`, `signal_table`),
iterates in bash's listing order (`EXIT`, signals ascending, then
`ERR`/`DEBUG`/`RETURN`) and bumps a `generation` on every mutation so the VM
knows when to re-sync process dispositions without diffing. `trap` itself is a
state-only handler here. It implements bash's surprising surface rule: when the
*first* operand is a signal specification there is no action, and every operand
is a signal to reset (`trap 0 2`, `trap 2 EXIT`); otherwise the first operand is
the action and `''`/`-` mean ignore/reset. A failing `trap` records a
**utility** failure on purpose — the §2.8.1 special-built-in rule would
otherwise exit the shell, and no shell does that for `trap 'x' SIGINVALID`.

**`ShellHost` grew two seams for `trap`.** `check_syntax(src) -> bool` validates
a handler at registration time (parsing is `baash-syntax`'s, which this crate must
not depend on), and `trap_saved_status() -> Option<Status>` answers the exit
status a bare `exit` inside the `EXIT` trap must reuse. Both are defaulted, so a
new host compiles without them.

**`baashzf` is a picker over standard input, and the terminal is not stdout.**
`list | baashzf` reads the whole list from descriptor 0, opens the controlling
terminal (`baash_sys::Tty`) for the screen, and writes the chosen line to
descriptor 1 — so the frames cannot end up in the pipe and the output cannot
end up in the frames. It is registered `Tier::Extension`, so a function or a
`PATH` command of the same name overrides it.

```text
list | baashzf      → the chosen line; 0 chosen, 1 nothing chosen,
                      2 cannot run here, 130 cancelled
```

There is no file operand, no `-q`, no multi-select, no preview and no
`$FZF_DEFAULT_COMMAND`: this is the picker the shell already had, plus the line
protocol, and the whole list is read before the screen opens. A list whose
standard input *is* the terminal is refused rather than read as candidates, and
so is a `TERM=dumb` terminal, which cannot paint a full screen. The terminal's
mode is restored by dropping the `Tty` **before** the chosen line is printed:
in raw mode a `\n` reaches the terminal without the carriage return the driver
would have added.

---

## baash-lang

**One object implements both traits.** `Vars` (read variables, positional
parameters, write) and `Shell` (the callbacks expansion needs) must be
implemented on the same type, because expansion takes `&mut S` where
`S: Vars + Shell`.

```rust
pub trait Vars  { fn get(&self, name: &[u8]) -> Option<&[u8]>;
                  fn positional(&self) -> &[Vec<u8>];
                  fn set(&mut self, name: &[u8], value: Vec<u8>) -> Result<(), SetError>; }
pub trait Shell: Vars {
    fn command_substitution(&CommandSub) -> Result<Vec<u8>, Error>;
    fn arithmetic(&Arithmetic) -> Result<Vec<u8>, Error>;
    fn pathname(&Field) -> Result<Option<Vec<Vec<u8>>>, Error>;
    // defaulted: process_substitution -> Unsupported, home_dir
}
```

**One seed for every hash table.** `baash_lang::hasher::seeded()` returns the
`ahash::RandomState` the shell's tables start from: fixed seeds, no read of the
operating system. The variable table and `AssocArray` both build from it, so
the two cannot drift apart, and a start pays no `getrandom`
(`docs/performance.md`).

This is a deliberate non-goal, not an oversight: the tables do **not** resist
hash-flooding collision attacks. A shell evaluates the code it is handed, and
if you are evaluating untrusted input with your shell you are fucked anyway —
the script already runs arbitrary commands with your privileges. `DESIGN.md`
§4.6 is where that decision is argued; bash's variable hash is fixed too.

- `get` must serve the specials `?`, `-`, `$`, `!`, `0` as ordinary lookups;
  `$#` is computed from `positional()`. `None` (unset) and `Some(b"")` (null) are
  different values and the difference is observable under `${x-}`, `${x:-}` and
  `set -u`.
- `pathname` returning `None` means *no match* — leave the word alone. Returning
  `Some(vec![])` would mean "matched nothing and vanished", which is `nullglob`
  behaviour and not the default.
- A field with **no active metacharacter is not a pattern**: it is its own
  pathname, so `expand_pathnames` passes it through without calling `pathname`,
  and `nullglob`/`failglob` never see it. `[` is the case that matters — it is
  the first word of every `[ -f x ]` — but the rule is general: a `[` opens a
  bracket expression only when a `]` follows, after an optional `!`/`^` and an
  optional `]` as the first member (glibc's `glob_pattern_p` asks the same
  question), so `[`, `[ab`, `[]` and `[!]` are words. `baash_lang::has_active_glob`
  is the one implementation; the expander's per-component check calls it too.
- `expand_words` returns `Vec<Vec<u8>>`. If the VM wants `SmallVec` argv it
  collects into it; the expansion layer does not guess the allocation strategy.
- `quote(bytes, ctx)` covers `Unquoted`, `DoubleQuoted` and `SingleQuoted`, and
  emits `$'\n'` for an unquoted newline (a bare backslash-newline is a line
  continuation and would corrupt the line). In `DoubleQuoted` a `!` becomes
  `"'!'"`: a backslash there would survive into argv, and double quotes do not
  inhibit history expansion, so the string is closed for one single-quoted
  bang. `baash-complete` must use this rather than its own escaping.

**Two properties, deliberately separate.** A part is *quoted* (glob-inert) or
not, and separately a part's bytes are *expansion results* (splittable) or not.
Literal source text is unquoted but never field-split — `IFS=:; a:b` is one
word — while unquoted literal text inside a parameter replacement word is
splittable — `${x:-a:b}` is two fields. Collapsing these into one boolean is the
classic way to get IFS subtly wrong.

**Arrays are part of the word model.** `ParamName::Element { name, subscript }`
is `${a[i]}` and `ParamName::Elements { name, star }` is `${a[@]}`/`${a[*]}`;
both carry the array's name. The subscript is a `Word` because it is expanded
first; for an indexed array the result is then evaluated with
`Shell::arithmetic_value`, for an associative array it is the key verbatim.
`ParamOp::Length` covers `${#a[@]}` and `${#a[i]}`, `ParamOp::Indices` is
`${!a[@]}`, `ParamOp::Indirect` is `${!a[i]}` (the element names a variable),
and `ParamOp::ArraySlice` carries the two bounds as words. `Vars::array(name)
-> Option<ArrayValue<'_>>` is how expansion sees the storage: an
`ArrayValue::Indexed(&BTreeMap<i64, Vec<u8>>)` in index order or
`ArrayValue::Assoc(&AssocArray)` in insertion order. `AssocArray` is
`baash-lang`'s (`crates/baash-lang/src/assoc.rs`): pairs plus a hash index, so
`${a[k]}` is a lookup rather than a scan of the other keys. That is why the
view is the container and not a pair slice — a `[(Vec<u8>, Vec<u8>)]` borrow
cannot carry the index, and `${a[k]}` would keep the linear walk the type
exists to remove. A scalar is a one-element array for reads, and a bare `${a}`
decays to element/key zero.

**Quoted and splittable, also for arrays.** `"${a[@]}"` uses the same
`Expanded::break_field` boundaries as `"$@"` — one field per element, zero
fields when empty — and `"${a[*]}"` joins with the first `IFS` character.
Unquoted forms are a single splittable expansion result. No third path was
introduced.

**Pattern operators carry their patterns as `Word`s** and match through
`baash-pattern` via `Shell::pattern_flags()`: `RemovePrefix`/`RemoveSuffix
{ pattern, longest }`, `Replace { pattern, replacement, mode }` with modes
`First|All|Prefix|Suffix`, and `Case { how, pattern: Option<Word> }` for
`${x^pat}`/`${x^^pat}`/`${x,pat}`/`${x,,pat}`. Case conversion applies
element-wise to `$@` and `a[@]`, like every other list operator.

There is no quote mask in the matcher, so quoted pattern bytes reach it as
backslash escapes (a quoted backslash becomes `\\`). Two rules follow from
bash and are tested: the enclosing double quotes do **not** quote a pattern
(`"${x##$p}"` behaves exactly like `${x##$p}`), and tilde expansion of a
pattern word ignores them too.

Decisions, each verified against bash 5.3.20 under `LC_ALL=C`: an empty pattern
strips nothing; in substitution an **empty match is never replaced** (copy a
byte and advance), while an empty pattern under `/#/` prepends and `/%/`
appends; the pattern/replacement separator is the first *unquoted* `/` after a
word parse; the four strip operators force `nocasematch: false` whatever
`shopt` says; case conversion matches one character at a time, ASCII only, in
byte units.

**Unsupported is still an error, not a guess** for what remains: `${!x}` on a
non-array, `${x@Q}`/`@E`/`@u` (every transformation except `@P`), and process
substitution return `ErrorKind::Unsupported` with the operator's span.

**Prompt strings have one expander.** `baash_lang::prompt::expand(template,
context)` decodes `PS1`-style backslash escapes into an `ExpandedPrompt`:
`bytes()` plus `non_printing()`, the byte ranges that came from between `\[`
and `\]` and must not count toward the display width. The line editor renders
`PS1` with it and `${x@P}` uses the same function, so the prompt a user sees
and the string a script gets cannot drift.

- Escapes, measured against bash 5.3.20 in `LC_ALL=C`: `\a \e \r \n \t \T
  \@ \A \d \D{…} \h \H \u \w \W \s \v \V \$ \# \! \j \l \nnn
  \\ \[ \]`. An unknown escape (`\z`) keeps its backslash, as does a
  trailing lone one. `\nnn` consumes up to three octal digits and fails *as a
  whole* when any byte in that three-byte window is not octal (`\1x` stays
  literal), wraps modulo 256, and drops a zero byte (`\400` is empty).
  `\D{}` means `%X`; `%V` is not implemented and formats as itself.
- `\$` is the prompt character, not a literal `$`: `#` for root, `$`
  otherwise. With `prompt_vars` (bash's default) the non-root form is written
  `\$` so the second pass removes the backslash; that is the whole
  `PS1='$'`/`'\$'`/`'\\$'` table.
- Inserted values (user, host, `\w`, `\s`, time) are double-quote escaped when
  `prompt_vars` is on, because a directory named `$x` must not be expanded by
  the second pass.
- `\[`/`\]` are removed from the bytes. An unmatched `\[` hides the rest of
  the string; a stray `\]` is ignored; a `\[` while one is open does not
  nest. The renderer consumes `non_printing()`; a caller that only needs bytes
  uses `into_bytes()`.

**The stock `PS1` is the tide-like default prompt, composed by the binary.** The
`PS1` *variable* keeps bash's `\s-\v\$ ` value — `${PS1@P}` and the
conformance case that reads it still decode bash's prompt — but the interactive
loop (`crates/baash/src/main.rs`, `prompt_state.rs`) paints
`baash_lang::prompt::tide_prompt` while the value is still that one.
`Interp::render_prompt` renders user templates only; the stock prompt needs
worker-fed git facts and must not run on the prompt path. The line is

```text
~/sr/gith/fo/nixos-config master ↑23 !2 ?5 $
```

`PROMPT_ICONS` decides whether the folder (U+F115) and branch (U+F418) glyphs
are drawn in front of the directory and the branch. They are private-use
codepoints, and a font without them draws a box, so the default is off: `1`,
`on`, `true` or `yes` in any ASCII case turn them on, and anything else —
including an unset variable — leaves them off. The variable is read when the
prompt is armed, so `PROMPT_ICONS=1` typed at the prompt takes effect at the
next one. With them on the line has one space after each glyph:

```text
 ~/sr/gith/fo/nixos-config  master ↑23 !2 ?5 $
```

`baash_lang::prompt::Paint` carries the three choices a caller makes — ANSI
colour, the light palette and the glyphs — so the composer takes one value
rather than three flags; `Paint::default()` is plain text with no glyphs.

The last command's duration is a segment of its own, dim, just before the
marker — the only segment that describes the past:

```text
~/sr/gith/fo/nixos-config master ↑23 !2 ?5 2.3s $
```

`PROMPT_DURATION` decides whether it is painted, read when the prompt is armed
like `PROMPT_ICONS`: `0`, `off`, `false` or `no` in any ASCII case never paint
it, `1`, `on`, `true` or `yes` always do, and unset — or a word the option does
not know — paints it from `baash_lang::prompt::DURATION_FLOOR`, 500 ms.
`baash_lang::prompt::show_duration` is that decision and
`baash_lang::prompt::format_duration` is the text (truncated, never rounded:
`1.2s`, `42s`, `1m02s`, `1h05m`). The value is the wall time the loop already
measures for the history row, so the prompt adds no clock of its own; the
segment belongs to the command, so a watcher repaint keeps it and the next
command replaces it. `tide_prompt` takes it as an `Option<Duration>`, because
the decision is policy and the composer only paints.

In a session that came in over `ssh`, `user@host` is the leading segment:

```text
barnabas@jupiter ~/src/bshell main ↑1 $
```

The marker is followed by one plain (unpainted) space, so the first character
typed does not touch it.

The marker is any of `SSH_TTY`, `SSH_CONNECTION` or `SSH_CLIENT` being set and
non-empty — `sshd` sets the first for an interactive login and the second for
every session, and a nested shell or tmux inherits them, so all three mean the
keyboard is not at this machine's console. The host is cut at the first dot (a
prompt does not need the FQDN, and `\h` does not print one). Nothing else
decides it: not `$TERM`, and not whether the terminal is local. The segment is
one ANSI colour (yellow), and it is captured when the prompt is armed.

Segments, in order:

* **cwd**, with a leading `$HOME` abbreviated to `~` and, with `PROMPT_ICONS`
  on, a Nerd Font folder icon (U+F115) in front. The root is kept, and so is the
  drive or share it names, because `HOME` is on one drive while the shell can be
  in a directory on another: `C:~/sr/gith/fo`, `C:/Wi/System32`, `E:/`,
  `//srv/share/Projects`. Every component but the last is shortened to the
  shortest prefix that is unique among its siblings in one `read_dir`, at least
  one character (`src` beside `swap` becomes `sr`, `github` beside `gitlab`
  becomes `gith`, `foo` beside `fzf` becomes `fo`); the last component is kept
  whole because it names where you are. A directory whose siblings cannot be read is
  shortened to two characters. `baash_lang::prompt::shorten_path` implements the
  rule and `PathAbbreviator` caches the answer per `(cwd, HOME)`, so the
  `read_dir`s run once per `cd`, not once per repaint. The last component is
  painted brighter than the rest.
* **the git branch**, with a Nerd Font branch icon (U+F418) when
  `PROMPT_ICONS` is on. It comes from
  `baash_lang::prompt::git_branch`: walk up for `.git` (a directory, or a file
  whose `gitdir:` names the real one for a linked worktree or submodule), read
  `HEAD`, and show `refs/heads/<name>` as the branch. Any other symbolic ref is
  resolved through loose refs, `commondir` and `packed-refs` and shown as a
  seven-character commit id; a detached `HEAD` is a raw object id and is
  abbreviated directly. It is all file reads — no `git`, no fork. An unreadable
  or absent repository omits the segment, never guesses.
* **`↑N`** commits ahead of the upstream and **`↓N`** commits behind it, each
  only when `N > 0` and the branch has an upstream.
* **`!N`** tracked files whose content, mode or existence differs from `HEAD` or
  the index (staged and unstaged count once; a rename is one file), only when
  `N > 0`.
* **`?N`** files git does not track, only when `N > 0`. The status run uses
  `--untracked-files=all`, so a new directory counts as its files, not as one
  entry.
* **the last command's duration**, when `PROMPT_DURATION` allows it: dim text
  from `format_duration`, `2.3s` before the marker.
* **`$`**, or `#` for root. One space on either side; the one after it is
  unpainted, so it cannot take the marker's colour.

The segments are one space apart; the counters are one segment whose members
are single-spaced too. A clean repository is
`~/src/bshell main $` — no empty counter slot.

The counters are computed in process by `gix` as a task on the shell's `compio`
runtime — a blocking walk on the runtime's pool (`crates/baash/src/git_prompt.rs`)
— never on the prompt path. `gix` status with
`UntrackedFiles::Files` yields modified tracked paths and untracked files as
distinct paths; ahead/behind is the commit-graph count reachable from `HEAD`
but not its upstream tracking ref (and the reverse), which is exactly
`git rev-list --count HEAD ^upstream`. The shell therefore needs no `git`
binary for the prompt. A 2 s deadline — `compio::time::timeout` around the
blocking walk, plus the flag passed to `should_interrupt_owned` — discards a
slow result rather than painting it. Runs are rate-limited to one per 500 ms,
never overlap, and back off for 5 s after a silent failure. The prompt paints the
last completed counters for the current directory; a `cd` drops them until the
first run for the new directory lands.

On a terminal the prompt uses ANSI SGR colours only — never 24-bit values — so
it follows the terminal's palette: blue for the directory and its icon, bright
cyan for the last component, green for the branch, its icon and the `$`, yellow
for `↑N` and `!N` (and for `user@host`), red for `↓N`, `?N` and `#`.
`NO_COLOR` or a non-terminal gets the same text with no escapes. The glyphs
are not colour and are decided on their own, by `PROMPT_ICONS`. Every coloured run ends with an SGR reset, so a path or a branch
containing an escape-looking sequence cannot paint the rest of the line.

The default is built directly from data, not decoded as a prompt template, so
a directory or branch containing `$`, a backslash or a `\u`-looking sequence is
painted once and cannot be expanded again. **A user-defined `PS1` always
wins**: the environment, an rc file or an assignment at the prompt replaces the
value and the normal template path renders exactly those bytes. The REPL's
legacy `[branch ~N]` suffix is appended only to user-defined prompts, because
the stock prompt already contains the branch and the counters. `N` there is
modified plus untracked. `PROMPT_GIT` turns the suffix off — `0`, `off`,
`false` or `no` in any ASCII case, read at each prompt like `PROMPT_ICONS` —
for a prompt that paints its own branch (starship, oh-my-posh); off also skips
the `git status` walk the suffix would have asked for. The stock prompt's own
branch is unaffected either way. A user-defined prompt is never repainted from
the stock one: the editor's idle backstop still asks, and `PromptState::refresh` answers
nothing unless the stock prompt was armed (otherwise a `PS1` set by
`PROMPT_COMMAND`, as starship's is, was replaced by an empty `$ ` one second
after it appeared).

`expand_with_variables(template, context, shell) -> ExpandedPrompt` is the
two-pass form: it decodes the escapes, then — when `context.prompt_vars` is set
(`shopt promptvars`, bash's default) — expands the result as if it were
double-quoted. `${x@P}` and the interactive `PS1`/`PS2` both go through it, so
they cannot drift. The second pass expands `$name`, `${name}`, `${#name}`,
`$@`, `$*`, the specials, `$((…))`, `$(…)` and backticks through the `Shell`
callbacks, and applies double-quote backslash removal. Measured against bash
5.3.20: a failing command substitution contributes nothing (its error goes to
stderr, the status is untouched) and a failing arithmetic expansion keeps its
text. Forms with an operator this scanner does not implement (`${x:-word}`,
`${a[0]}`) are copied through **literally** rather than guessed at; a full
implementation needs the word parser, which is the front end's job.

`prompt_vars` off is exactly `expand()`: no second pass, no double-quote
escaping of inserted values, and `$PWD` in `PS1` prints as `$PWD`. `\!` and
`\#` expand in both modes, because they are first-pass escapes. The second
pass runs **per non-printing stretch**, so `non_printing()` indexes the final
bytes: `PS1='\[\e[1;32m\]\u@\h\[\e[0m\] \w\$ '` keeps two ranges
(0..7 and 14..18 after `ada`/`lab`), which is what lets the editor put the
cursor after a coloured prompt that also contains a variable. `ExpandedPrompt`
is `Clone + PartialEq + Eq` and has `bytes()`, `into_bytes()`,
`from_bytes(plain)`, `non_printing()` and `is_non_printing(offset)`.

The editor does **not** expand anything itself: the shell renders both prompts
before each line (it is the only party with the variable table and an
interpreter for `$(…)`). `PromptContext::default()` reports the crate version
for `\v` (`major.minor`) and `\V` (full), and `shell` as `baash`; root, user,
host, home and cwd come from the process when the caller does not override
them.

**Protocol announcements are a preamble, not part of the prompt.**
`Editor::set_preamble(bytes)` stores bytes the editor writes once, immediately
before the next line's prompt: after `enter_raw`, before the first frame. They
do not go through the frame because they have no display width and the
renderer would count them, and they are written once per *line*, not once per
repaint, so a keystroke cannot repeat them. The shell sets two announcements:
the window/tab titles (`baash_sys::osc::title`, from
`baash_lang::prompt::window_title`) and the OSC 7 cwd report
(`baash_sys::osc::cwd_report(cwd, host, flavour)`). Both are re-sent on every
prompt. The cwd is re-sent because a child process (`ssh`, a container) can
leave the terminal's copy of the directory stale while the shell's `PWD` is
right; the title is re-sent because it names the directory the prompt is
about, and a title that only changes on `cd` would be wrong after `cd` through
a symlink anyway. The cwd payload is a file URI — the host is included, and
the path is percent-encoded byte by byte, so a name that is not UTF-8
reproduces exactly and `?`, `#` and `%` cannot turn a directory name into a
query or fragment. Windows also gets ConEmu's `OSC 9;9;"NATIVE\PATH"`; a path
with no truthful URI form (UNC, drive-relative) writes no cwd report, and
`TERM=dumb` suppresses the whole preamble.

The editor brackets the prompt itself with OSC 133 `A`/`B`
(`baash_sys::osc::PROMPT_START`/`PROMPT_END`): `A` after the preamble and
before the prompt's first byte, `B` after the first frame. They are written
once per `read_line`, so a repaint does not repeat them, and `TERM=dumb`
suppresses them as well. The `C`/`D` pair is the loop's, not the editor's:
`Editor::command_started(command)` and `Editor::command_finished(status)`
bracket `run_named`, the text going out percent-encoded as kitty's
`cmdline_url` with the submitting newline removed, and the status as the
parameter of `D`.

`Editor::notify(text)` writes `OSC 9` for a command that outlived
`BAASH_NOTIFY`, after `D` and between commands, so a child never sees it;
`TERM=dumb` suppresses it like the marks. The loop decides *when*, because only
it knows how long the command took, and the editor writes it, because it owns
the terminal and knows whether it can read control sequences
(`docs/terminal.md` §13).

**The transform letter is a `Shell` seam.** The parser classifies every
`${x@…}` as `ParamOp::Unsupported(UnsupportedOp::Transform)`; it does not copy
the letter into the word. `ParamOp::Transform(Transform)` is the direct form
(the fixture parser produces it), and expansion resolves the generic form with
`Shell::transform_operator(&span) -> Option<Transform>`. `baash-vm` must
implement it by reading the byte after the last `@` from the chunk being
evaluated — `self.line_source`, **not** `self.current`, because a command
substitution evaluates its chunk without replacing `current`:

```rust
fn transform_operator(&self, span: &baash_lang::Span) -> Option<baash_lang::Transform> {
    let text = self.line_source.bytes().get(span.clone())?;
    let at = text.iter().rposition(|&byte| byte == b'@')?;
    baash_lang::Transform::from_letter(*text.get(at + 1)?)
}
```

The default returns `None`, so a `Vars` source with no source text keeps the
honest unsupported error. `Shell::prompt_context() -> PromptContext` has a
default built from the process environment (user from `/etc/passwd` by
effective uid, host from `/proc`, cwd from `current_dir`, local time from
TZif). `baash-vm` overrides it with what only it knows: the logical
`$PWD`/`$OLDPWD`/`$HOME`/`$USER`/`$HOSTNAME`, the background-child count
(`\j`; there is no job table),
`prompt_vars` from `shopt`, last-failed, root, `\l` (the tty basename from
`/proc/self/fd/0`, `tty` when stdin is not a terminal) and the two numbers
below. An interactive shell also starts with bash's `PS1='\s-\v\$ '` and
`PS2='> '` as *variables* (unexported), which is what `${PS1}` and `${PS1@P}`
read; `unset PS1` renders an empty prompt, like bash.

**History expansion is a pure text transform in this crate.**
`baash_lang::histexpand` turns `(typed line, &[Entry], &mut Session)` into an
`Expansion { text, changed, print, print_only }` or an `Error { kind, token }`.
It does no I/O and knows nothing about options or the interpreter; the binary
owns the policy (interactive, `histexpand` and `history` on) and the printing.

- `Entry::new(number, text)` takes the history number (`history -n` is not the
  index) and the text; the caller passes the ring *without the line being
  typed*. `Session` carries what bash keeps across lines: the last
  substitution (`:&`, empty `:s//new/`), the last `!?string?` search and its
  matched word (`!?` with no operand, `%`), the quote state that spans `PS2`
  lines, and the here-document queue whose bodies are never expanded.
- `Session::expand_line` is the one-line form (interactive stdin);
  `Session::expand` preserves newlines and expands each physical line with the
  same state. `Session::abandon_command` clears the quote/here-doc state after
  a failed event, because bash abandons that command.
- `changed()` is false when the line contains no expandable `!`, which means
  the caller must not record, echo or prefill anything. `print()` is a `:p`
  that appeared; `print_only()` is true only when the *last* modifier was
  `:p`, because bash executes `!!:p:q` after printing it (measured).
- Syntax: `!!`, `!n`, `!-n`, `!string`, `!?string?`, `!#`; word designators
  `0`, `n`, `^`, `$`, `*`, `%`, `x-y`, `x-` (up to but excluding the last),
  `-y`, `x*`; modifiers `h`, `t`, `r`, `e`, `p`, `q`, `x`, `s<d>old<d>new<d>`,
  `gs`/`as`, `&`, `g&`; and quick substitution `^old^new^` at the start of a
  line (a remainder starting `:` continues as modifiers, anything else is
  appended).
- Measured bash 5.3.20 rules that the implementation encodes: single quotes
  and `$'…'` inhibit expansion, double quotes do not (but `!"` before the
  closing quote is literal), an odd run of backslashes escapes the `!`, `#`
  starts a comment only at a word start, and `!` followed by a blank,
  newline, `=`, `(`, `)`, `;`, `&`, `|`, `<` or `>` is literal. Words selected
  by a designator are split quote-aware (the quote bytes are kept) and
  rejoined with single spaces; `h`/`t`/`r`/`e`/`q` then apply to the whole
  joined result, while `x` splits it again. `$` falls back to word 0 for a
  one-word event; `*` is empty there; `^` out of range is `bad word
  specifier`.
- There is **no `!{…}` event form in bash**: `!{echo}` is an event named
  `{echo}` and fails like `!{xyz}`. That is the implemented behaviour; the
  zsh-style brace form was deliberately not invented.
- Error messages are the bash shape (`!tok: event not found`,
  `:spec: bad word specifier`, `c: unrecognized history modifier`,
  `:s…: substitution failed`); the caller prefixes the shell name. A failed
  expansion preserves `$?` and abandons the line.
- Not implemented: `:G` (per-word substitution) and `histchars`; `histreedit`
  is accepted by `shopt` but not wired, while `histverify` is the binary's.
- `history -p` is **not** routed through this module yet (it still prints its
  operands unchanged); see `docs/state.md` §4.

**Brace expansion is stage 0, and it is the only switchable stage.**
`expand_braces(&Word) -> Vec<Word>` runs before tilde expansion in
`expand_word`/`expand_word_with` when `Shell::brace_expansion()` is true
(default true, bash's setting); `Mode::Assignment` never runs it, because bash
does not brace-expand an assignment value (`v={X,Y}` stays literal). The stage
works on `Part`s and never flattens to bytes: only `LitKind::Unquoted` bytes
are structural, so `"…"`, `'…'`, `\x` and every opaque part (`Param`, `CmdSub`,
`Arith`, `ProcSub`, `Tilde`) are inert — that is what keeps `${x:-{a,b}}`
literal, since the replacement word is a separate expansion unit. Alternatives
are slices of the original parts (their quoting kinds preserved) or, for a
range, new unquoted literals; parts the stage did not touch reach the later
stages unchanged and are expanded exactly once (`{a,b,c}-$((i++))` evaluates
the arithmetic once per word). `baash-vm` overrides `brace_expansion()` from
`opts.braceexpand`, which is the `set +B` switch.

Rules measured against bash 5.3.20 under `LC_ALL=C`: a group expands when its
contents hold a top-level comma or parse as `x..y[..step]`; an unmatched `{`
ends the scan for the rest of the word (`{{a,b}` stays literal, the suite's
primary, where bash expands the inner group; complete groups to its left still
expand, so `{a,b}_{` is `a_{ b_{`); range steps use their magnitude with the
endpoints' direction, and zero means one; zero padding is triggered by a
leading zero on an operand (a leading `+` suppresses it) with the width of the
wider operand including its sign; character ranges need both endpoints to be
single ASCII alphabetic bytes. A range that does not parse (overflow, quoted
endpoint, `0x1`, `1...3`) leaves the group literal rather than erroring.

**Errors** are `baash_lang::Error { kind, span }` with `Display`, `code()` and
`diagnostic() -> baash_diag::Diagnostic`. Codes 301–308 are provisional; 302 is the shell-wide `CAPABILITY` code.

Documented deviation: for unquoted `$@` inside a `${…}` replacement word we
apply the ordinary unquoted rules, where bash space-joins and suppresses
splitting. Every DESIGN §3.3 Tier C case, including `${x:-"$@"}`, matches
bash 5.3.20.

---

## baash-syntax

**Two entry points, and the difference matters.** `lex(src) -> Vec<Token>` is the
token stream for highlighting and simple scans. `lex_full(src) -> Lexed` adds
what the parser needs: `{ tokens, heredocs, unterminated }`. Here-document bodies
and delimiters only appear as `TokenKind::HereDocBody` /`HereDocDelimiter` in
the full form; a consumer that colours them must use `lex_full`. Bodies are
**not** shell code and are styled as literal data, not as commands.

**Words are `baash_lang`'s types, re-exported.** `baash-syntax` re-exports
`Word`, `Part`, `Lit`, `LitKind`, `ParamExp`, `ParamName`, `ParamOp`,
`CommandSub`, `Arithmetic`, `ProcessSub`, `TildeSpec`, `UnsupportedOp`. There is
no parallel word model, deliberately.

**The AST is owned and flat**: `Ast { root, nodes: Vec<Node>, heredocs, tokens }`
with `NodeId` indices, not a boxed tree and not an arena. Two consequences:
recursion on the AST is bounded by construction, and the parser enforces an
explicit `max_depth` (default 200) that yields a diagnostic instead of a stack
overflow. Node kinds: `Empty, List, AndOr, Pipeline, Simple, If, For,
ForArith, While, Case, BraceGroup, Subshell, Function, Redirected, ArithCommand,
TestCommand, Timed`.

**`ParseOpts { posix_mode, extglob, max_depth }`** is local to the front end on
purpose; the shell maps its own options onto it. `parse(&SourceFile)` is a
default-profile wrapper over `parse_with`.

**`NeedMoreInput` is the PS2 signal**, produced for an unterminated quote,
substitution, `(`, `{`, `if`, `do`, `case`, here-doc, redirect target, and
dangling pipeline/and-or tails — each with the opener's span and the `Expect`
set.

**Expectations answer for the cursor.** `expectations_at(src, offset, opts)`
reports what may be typed *at* `offset`, not after the token that ends there:
`ec` at 2 is `Command`, `ls ` at 3 is `Word`, `for f in ` at 9 is `ForList`.
Ordering is most-specific first: a compound's own keyword precedes the generic
command slot (`if true; ` → `[Then, Command]`), so read the first entry for the
headline and the last for the innermost slot the cursor is in.
`expectation_sites_at` is the same answer with the span that governs each
expectation. `expectations_after` keeps the old "slot after the prefix" answer
for callers that need it. Inside an unclosed `[[ … ]]` the answer is
`Expect::TestOp`, and its site's span is the operator just typed (or being
typed) — no consumer counts unbalanced `[[`. A redirection target reports
`Expect::RedirectTarget` whether the target has been typed or not. The closing
keywords are reachable: `Then`, `Do`, `Done`, `Fi`, `Esac`, `In` and
`FunctionBody` appear once a list boundary makes them legal.

**Open constructs are a stack.** `lex_full` returns
`Lexed { tokens, heredocs, unterminated, open }`; `open` is the chain of
constructs still open at end of input, **innermost first**, each with its
opener span and `content_start` (the first byte of the construct's content).
`open_constructs_at(src, offset)` is the same chain at an arbitrary offset.
`Unterminated` carries the same `content_start`, and its `opener` is the whole
opening delimiter (`$'`, `${`, `$(`, `$((`, `<(`, `((`, the quote byte, the
backtick). No consumer encodes opener widths, and a word containing a
substitution is still one token: the chain is the nested view.

**Redirections carry their split.** A redirection is still one token, but
`redirect_op_len(text)` (and `Token::redirect_op_len`) give the length of the
file-descriptor prefix plus the operator, and `Token::redirect_target` returns
the fused target's span. The operator set is defined once, in `baash-syntax`;
consumers must not carry their own.

**Tokens have simple-command roles.** `classify_tokens(tokens, src)` returns a
`TokenRole` per token, in order: `Assignment`, `CommandWord`, `Argument`,
`RedirectOperator`, `RedirectTarget`, `Boundary` (an operator, newline or
reserved word that ends the command) or `Filler` (layout, comments,
here-document data). Command boundaries come from the grammar, not from a
keyword table in the consumer, and a separate redirect target is not an
argument.

**One word can be parsed on its own.** `parse_word(src, opts)` and
`parse_word_at(src, offset, opts)` consume exactly one word — for `[[ … ]]`
operands, `case` patterns (without the terminating `)`) and `$…` constructs
inside here-document data — and reject a second word or an operator with
`ParseWordError::{Missing, Trailing, Unterminated, Invalid}`. Every span and
diagnostic is relative to the caller's `src`; nothing is synthetic. Leading
layout is skipped, trailing layout allowed.

**Array literals are structured.** `Assignment.array:
Option<Vec<ArrayElement>>` and `SimpleCommand::array_args: Vec<ArrayArg>` carry
`ArrayElement { span, index: Option<ArrayIndex>, value: Word }`;
`ArrayIndex { subscript: Word, append }` is the `[k]` / `[k]+=` prefix. The
distinction is structural on purpose: `[k]=$v` is one scalar element while a
bare `$v` field-splits. `ArrayArg` additionally carries the variable `name`
span and its own `append`, and the argument in `words` is still a quoted
placeholder holding the raw text (the VM matches it). The parser only accepts
array-literal arguments after `local`/`declare`/`typeset`/`export`/`readonly`/
`alias`/`eval`, matching bash.

**Subscripts may contain spaces and `=`.** `a[1 + 2]=v` is stitched back
together from several tokens (bash's parser does the same), and
`a[x=1]=v`'s assignment `=` is found after the closing bracket.
`a[$(cmd)]=v` is still refused by design (DESIGN §3.3), but `${a[$(cmd)]}` is
not: the expansion subscript is an ordinary word.

**Codes (1xx)**: 1 unterminated, 2 need more input, 3 unexpected, 4 bashism,
5 array subscript, 6 depth, 7 here-doc.

Known limits, accepted rather than hidden: `select` and `time` parse as command
words; `$"…"` gets double-quote semantics without locale translation; the
`$( … )` end scanner tracks `case` state heuristically, so a *pattern* literally
named `esac` can confuse it; CRLF scripts fail the way bash fails; and
`a[$(cmd)]=v` is refused by design (DESIGN §3.3), so scripts relying on
`shopt eval_unsafe_arith` will not parse.

---

## baash-complete

**Call `apply`, do not re-implement insertion.** `Menu::insertion(i)` returns
already-quoted bytes (trailing `/` for a directory, trailing space for a unique
non-directory), and `Menu::apply(&mut line, i)` splices it in and returns the new
cursor position. The editor must use these: quoting comes from
`baash_lang::quote` with the context the parser derived, and a second
implementation of that logic will disagree.

**`replace` is not `word_span`.** `replace` starts *after* an opening quote,
`${`, `((` or `=`, so inserting never deletes the opener. The editor replaces
`replace`, not the word.

**Ranking tiers are semantic, not advisory.** `tier` 0 = exact-case prefix,
1 = caseless prefix, 2 = fuzzy (`score` holds the nucleo score). The vector is
already ordered by (tier, frecency, score). If a consumer filters, it must
preserve order; it must not re-sort, because typed-prefix matches outranking
fuzzy ones is the product promise (§6.5).

Tier 2 is a "these characters, in order, somewhere in the name" match, not a
case test — tier 0 is the tier that rewards the typed case. So a needle that
carries uppercase is folded, with the name it is matched against: once the
needle has case, nucleo is case-sensitive, and its prefilter loses matches
that follow a non-ASCII prefix (`Yuyo` never found
`ゆよゆっぺ (Yuyoyuppe) …` while `yuyo` did). A lowercase needle is already
matched caselessly, so nothing is folded for it. A path candidate is scored on
the component *before* a trailing `/`, so a directory is matched by its name
and not by the empty string after the slash.

**The snapshot traits are `Send + Sync` and return owned data.** `VarNames::names`,
`History::entries`, `ShellNames::functions`/`aliases` all return
`Vec<Vec<u8>>`. `baash-runtime` therefore cannot hand over a borrow of live
interpreter state; it must supply a snapshot or a `Mutex`-backed view. This is
deliberate: completion runs while the editor holds the terminal, and it must not
observe a half-mutated shell.

**After `cd`, call `set_root`.** `invalidate_commands` is only needed for the
pathological case; the `PATH` index already notices changes. The binary does
both the after-command `set_root` and a full refresh before every prompt, so a
`PWD` set by an rc file or by `PROMPT_COMMAND` is also honoured.

**The engine outlives the prompt; its sources do not.** The editor borrows
`&dyn Completer` once for the whole interactive loop, so every mutable source
has a `set_…(&self)` seam — `set_vars`, `set_shell_names`, `set_history`,
`set_case_tags`, `set_specs`, `set_path_var`, `set_home` — and the shell
replaces the snapshots in `refresh_prompt`. `set_path_var` is a no-op when the
value is unchanged, so a per-prompt refresh does not throw away the `PATH`
index. The consuming `with_…` builders are for tests and one-shot engines.

**Command position is a deduplicated union.** `PROVIDERS` answers
`Expect::Command` with aliases, functions, builtins, keywords, `PATH`
executables, variables and history; `Candidate::dedupe` keeps one entry per
insertion text, at the position of the first provider (bash's order: aliases,
functions, builtins, keywords, `PATH`). Keywords also answer a wrapper's
argument (`sudo wh<TAB>`), which is a command slot. `$HO` is a variable slot: a
candidate that starts with `$` is `Insertion::Source`. Inside `${…}` a bare
name is offered as `NAME}`, because bash closes the expansion (`${PA<TAB>` →
`${PATH}`) and a name without the brace would not re-parse.

**A command word with a path is filtered to what could run.** `./`, `../bin/`
and `dir/x` in a command slot (`Expect::Command`, or a wrapper's argument such
as `sudo ./`) make the `PATH` index inapplicable, so `PathProvider` answers
from the typed directory. It uses `PathMode::Commands`: executable regular
files (any `x` bit; a symlink is followed; on Windows any file until `PATHEXT`
is modelled) plus directories, because `./sub/` is how the next component is
reached and bash-completion adds directories with `-o plusdirs` as well. A
non-executable file is left out: choosing it would run `./notes.txt` and fail.
An ordinary argument (`cat ./`) is a file slot and still lists every entry.

Two rules keep a path word from collecting names: the command slot consults
only `PathProvider` (`default_candidates` narrows the table for a path-like
command word), and a prefix ending in `/` has an empty final component, so
ranking skips the fuzzy tier instead of matching every name (`./r` used to
offer the keyword `for`).

**`-F` is a handoff, and the handoff is the API.** The engine exposes
`CompletionEngine::deferred(line, cursor) -> Option<Deferred>` (the rule names a
function and the slot is an argument) and
`CompletionEngine::deferred_menu(&Deferred, &Replies) -> Menu` (build the menu
once the function has answered); `Deferred` carries the function name,
`COMP_LINE`/`COMP_POINT`/`COMP_WORDS`/`COMP_CWORD` and the `$1`/`$2`/`$3`
positions, `Replies` carries `COMPREPLY` and the effective `-o` options.
`CompletionEngine::set_word_breaks` supplies the shell's `COMP_WORDBREAKS`, and
`PathProvider::is_directory` answers whether a `-o filenames` reply is a
directory. Nothing in this crate runs shell code.

**Programmable completion is data.** `Spec` is what the engine needs from a
`complete` rule (`-W` words, `-A` names, `-P`/`-S`, `-o` options, the raw `-F`
name) and `SpecSource::spec(command)` is the lookup. `baash-runtime` owns the
registry and this crate must not depend on it, so `crates/baash/src/complete.rs`
translates a cloned `CompletionTable` into `Spec`s. Rules are consulted only
for an argument slot: not the command word, not a redirection target, not an
assignment value.

`Action` maps the `-A` names this crate can generate onto its own providers:
`alias`, `arrayvar`/`export`/`variable` (bare names, no `$`),
`builtin`/`helptopic`, `command`, `directory`, `file`, `function`, `keyword`,
`signal`. The rest (`setopt`, `shopt`, `user`, `group`, `hostname`, `job`,
`service`, `binding`, `disabled`, `enabled`, `running`, `stopped`) need shell
state this crate does not have and offer nothing; `complete` still accepts
them. `-P`/`-S` decorate *after* matching (`compgen -P pre -W 'one' -- o` is
`preone`, `-- pre` is nothing). `-o nospace|default|bashdefault|dirnames|plusdirs`
are applied; `filenames` has no effect on `-W`/`-A` results (they are already
inserted as literals) but appends `/` to a directory reply from `-F`, and
`noquote`/`fullquote` are accepted and ignored.

`-W` word lists are split on the shell's `IFS` by the bridge and **not
expanded**: expansion is shell code (`$(…)` would run on every prompt refresh),
which is the same blocker as `-C`/`-G`. `-C` (run a command) and `-G` (expand a
glob) are still not run from the completer; a rule whose only source is one of
them is reported as absent, so the command keeps the default completion instead
of losing it.

`-F` is a handoff. `CompletionEngine::deferred` decides that a function must
run and assembles bash's input — `COMP_LINE` is the *current command* (bash
trims at the last separator), `COMP_WORDS` is split on `COMP_WORDBREAKS` rather
than by the grammar (a break character is an element of its own, quotes stay in
the word, an empty current word is an empty element), `COMP_CWORD` indexes it,
`COMP_TYPE`/`COMP_KEY` are 9, and the function's `$1`/`$2`/`$3` are the
command, the current word and the previous one. The shell's `ShellCompleter`
sets those variables, runs the function through `ShellHost::call_function`,
reads `COMPREPLY` and the `compopt` options back, and
`CompletionEngine::deferred_menu` builds the menu: replies are **not** filtered
against the typed prefix (bash trusts the function), `-P`/`-S` decorate them,
`-o nospace` suppresses the space, `-o filenames` turns a directory reply into
`name/` without a space, and an empty reply falls back to
`-o default|bashdefault|dirnames`; `-o plusdirs` adds directories to replies.

The function's standard output **and standard error** are captured
(`ShellHost::call_function_captured`, the `$(…)` mechanism) instead of printed:
the editor owns the terminal in raw mode with an unflushed frame. Both streams
go to one capture, in the order they were written, because a script complains on
the second and the shell writes its own diagnostics there — a completion
function that hits a rejected construct (`nix`'s is a `<(...)` loop) used to
paint that diagnostic into the middle of the typed line. `ShellMenu::output`
carries the bytes back, including from a run that failed: the editor erases the
frame, writes the output where the frame was and repaints the prompt and line
below it — bash's order, so a function that warns while completing keeps its
message without garbling the line.

A function runs to completion on the main thread, exactly as it does in bash:
there is no deadline, so a slow script delays that Tab (and nothing else — the
frame is painted when the completion returns). A budget would need the
interpreter to abandon the function mid-run, which is a separate decision.

A function that returns status `124` asks for the completion to be retried after
it changed the rules — bash-completion's `-D` loader sources a command's script
and returns 124 — so `ShellCompleter` refreshes the engine's snapshot and looks
the rule up again, at most four times. Any *other* non-zero status is ignored:
bash uses `COMPREPLY` whatever the function returned, and bash-completion's own
functions end with a test that fails whenever it happens to (`ls --<TAB>` on
Windows: `_comp_complete_longopt` returns 1 with 61 candidates, and bash
completes all 61). The function's output is painted above the prompt either way.
The `-D` default is visible to the engine
because `CompletionTable::get` falls back to it, and `COMP_WORDBREAKS` is read
from the shell before every prompt (`CompletionEngine::set_word_breaks`) so the
`COMP_WORDS` split follows what bash-completion sets.

`cd`, `pushd`, `popd`, `rmdir` and `mkdir` get a built-in rule expressed as
data: `-A directory` with `-o default`, so `cd /tm<TAB>` offers `/tmp/` and
`cd $HO<TAB>` still falls back to the variable provider.

**Ranking uses nucleo's greedy matcher.** `nucleo-matcher` 0.3.1's optimal
matcher panics (`should have been caught by prefilter`) on ordinary ASCII
subsequences such as `HOSTNAME` ← `HOM`, and a menu candidate must never take
the shell down; greedy matching is `O(n)` as well. Tiers and frecency — not the
fuzzy score — are the product promise, so this is a robustness choice, not a
behaviour change.

**`Candidate::display` is not sanitised.** A hostile filename can carry
newlines or control bytes into the menu. The editor must flatten it when
painting.

**The context is derived, not guessed.** `context` uses
`open_constructs_at` for the nesting stack, `expectations_at` for the slot at
the cursor, `Token::redirect_op_len` for a fused redirection, and
`classify_tokens` for the command word and argument index. It does not
re-enter substitution bodies, count `[[` tokens, or carry a redirection
operator table. `Ctx::expect` is the last entry of `Ctx::expects` (the
innermost slot); the earlier entries are the construct's own keyword
candidates.

**`Ctx::words` is the simple command so far, command word first.** A provider
that knows a command's grammar needs it to know which subcommand the cursor is
in (`git -C dir checkout --` is not `git --`). The words are the lexer's token
text, so a quoted argument keeps its quotes: a quoted word is not a subcommand.
Assignments and redirection targets are not in the list.

**Static per-command data is a separate crate with a generated file.**
`baash-complete-data` carries `Cmd`/`Flag` tables for every command carapace
knows (916 commands, 58,227 options), generated by `scripts/carapace-data.py`
from carapace-bin (MIT); the file is committed, so the Rust build needs neither
Go nor a JSON parser. The data is behind the `carapace` feature, which is
opt-in in `baash` (`--features carapace`): the tables are about 14 MiB of
release binary, and without them the engine, the `complete` model and
bash-completion still answer. The crate is separate for build time: the tables
are megabytes that change only when the generator runs, while
`baash-complete` is edited constantly. Regenerate with `just carapace-data` and
read the diff. `CarapaceProvider` answers `Expect::Word` and is first in the
`WORD` table, because a subcommand (`checkout`) must win over a same-named file.
It walks `Ctx::words` from the root, skipping an option and the value it takes,
and offers the current node's subcommands (described) for a plain word or the
options of every node on the path (described, `--long`/`-s`) for a word that
starts with `-`. An option that takes a value does not append a space. Dynamic
values (branches, containers, packages) are not in the tables and stay with
`complete -F`; a position the walk cannot resolve ends at the last known node
rather than guessing.

**A `carapace` binary on `PATH` is asked at runtime, and the order is
`external carapace > static tables > complete -F > the data engine`.**
`BAASH_CARAPACE_SKIP` takes a named command out of both carapace tiers: a
whitespace-separated list of command names, matched the way the binary is asked
for them (the basename, without a Windows `.exe`, and case-insensitively there),
with a bare `*` meaning every command. It is read at Tab time from the shell's
own variables, so a startup-file line or an unexported assignment both work. The
escape hatch exists because a non-empty answer is not necessarily a useful one:
carapace completes a slot it has no spec for with its `ActionFiles` fallback,
and that file list then shadows the command's own `complete -F` script — a
bash-completion script completing house-specific recipe arguments is the case
that found it. The runtime lookup lives in `crates/baash/src/carapace_ext.rs`,
not in `baash-complete`: it needs `baash-sys` to spawn, and this crate
deliberately has no process dependency. It is independent of the `carapace`
feature — the tables may not be compiled in, and the binary is still asked. The
command is invoked directly, not through carapace's bash integration:

```text
carapace <command> export <command> <argument>... <current-prefix>
```

`<command>` is the command word reduced to its basename; the words after
`export` include the command again and the last one is the word being completed
(an empty argument for an empty prefix). `export` is carapace's
machine-readable shell format: one JSON object with `values` (`value`,
`display`, `description`, `tag`), `messages`, `nospace` and `usage`. No
`COMP_*`/`CARAPACE_*` environment is needed, and this code does not set
`COMP_LINE`: carapace 1.8.1's bash patch would then replace the argv words with
its own `shlex` split of that variable. (Verified against carapace 1.8.1;
`carapace git export git checkout ''` lists branches, `carapace git export
checkout --` answers root flags instead, an unknown command prints nothing and
exits 0, and a dynamic action that cannot run exits 0 with `values: []` and
`messages`.)

The lookup is a polled state machine, not a blocking wait.
`ShellCompletion::begin` starts the child and returns `Pending`; `poll` is a
zero-timeout readiness check plus `waitpid(WNOHANG)`, driven by the editor's
wait loop; any editing keystroke calls `cancel`, which kills and reaps (Enter
waits for the answer instead); `TIMEOUT` (500 ms) bounds a silent process.
Non-zero exit, I/O error, invalid JSON, an empty `values` array, and the
deadline all fall through to the next source, never a panic and never a blocked
prompt. `CompletionEngine::carapace_menu` is the static half of the same
precedence: the hook asks it before `deferred`, because `gather` lets a matching
`complete` spec short-circuit the providers (the requested order is static
carapace *before* `-F`).

Known copies: the builtin-name and keyword lists are duplicated from
`baash-runtime` because the dependency runs the other way, and `SIGNALS` is
spelled the way bash's `compgen -A signal` prints it (`SIGHUP`, `EXIT`, …).
`compgen -A signal` in this shell still prints the runtime's short names
(`HUP`); that existing inconsistency is a `baash-runtime` fix, recorded here so
the completion menu is not "fixed" to match the wrong spelling.

---

## baash-utils

**The table is the surface.** `run(argv) -> Option<i32>` runs `argv[0]` when it
is embedded and returns `None` otherwise, so the caller keeps its own "command
not found"; `contains(name)` answers the same question for resolution, and
`names()` is the table in order (tests, documentation). The vm consults them
only after `PATH` resolution failed, so an external utility always wins — an
embedded `sort` never shadows `/usr/bin/sort`.

**Two tables, one dispatch.** `UTILITIES` is uutils, one `uu_*` crate each, run
on a per-utility worker thread because uucore's message catalog is thread-local
and holds one utility's strings. `NATIVE` is the utilities written here, which
today is `clear` alone — ncurses owns the name, uutils has no copy of it, and a
Windows `PATH` has no `clear.exe` (`cls` is a `cmd.exe` built-in) — and they run
on the caller's thread, because there is no catalog to install.

**A body writes to the descriptors the shell gave it.** The vm applies the
redirection plan around the call, so a body writing to its own stdout lands in
the command's redirect and one opening a file by name does so in the shell's
working directory. That is why the selection rule (`docs/portability.md` §6)
rejects utilities that fork or replace the process.

**Five utilities run in a child, not in this process.** `ISOLATED` holds
`awk`, `grep`, `sed`, `find` and `xargs`: their bodies exit from `uumain`, or
turn `SIGPIPE` back to its default, or print a name taken from the process argv,
or (awk) run a program that can `exit` and can panic on a path the crate has not
written yet — none of which a shell may do to itself (`docs/portability.md` §6.2
records the measurement and the reasoning). The protocol is one hidden flag: the
shell spawns `HOST --__embedded NAME ARGS…`, where `HOST` is registered once
with `set_host_executable` (the binary calls it first thing in `main`); the child
handles the flag *before* any of the shell's own option parsing, and the body
installs its own message catalog (`uucore` 0.10's, which `grep` and `sed`
speak — `awk` has none) before running. Without a registered host, `run` refuses
an isolated utility with status 127 rather than spawning an executable that
would not understand the flag.

`command NAME`, like any other invocation, reaches a body: `command` bypasses
functions and aliases, not the shell's own utilities (`docs/portability.md` §6.2
has the measurement). That is load-bearing for bash-completion, whose `_comp_awk`
and `_comp_tail` helpers are `command awk` and `command tail`.

**A body that opens a file by name asks the mount first.** The embedded
bash-completion tree is a mount, and a child cannot read a mount; bash-completion
hands `awk` a path into it (`${BASH_SOURCE%/*}/../helpers-core/…awk`), so the
binary registers `bash_completion::mounted_file` with `set_file_source` and the
awk driver resolves `-f` and input operands through `mounted_file` before
`std::fs`. It is the only body that asks, and the only one that can: the uutils
bodies open their own files (`docs/portability.md` §6.2).

**A child is given the shell's exported environment; an in-process body is
not.** `run_with(argv, Some(&vars.envp()))` is what the vm calls, so an isolated
utility sees exactly the `KEY=VALUE` list an external command would — `awk`'s
`ENVIRON` is correct because of it, and `LC_ALL=C grep` means something in a
child. The in-process bodies still read `std::env`, which no shell command
changes, so `LC_ALL=C sort` inside a script does not change the embedded
`sort`'s collation and `TERM=dumb clear` differs from `clear -T dumb`
(`docs/portability.md` §6 records it as a gap; publishing the environment around
an in-process call is the fix, and it is unsafe to do while workers run).

---

## baash-vm (tree evaluator)

**Which built-ins the executor owns.** `break`, `continue`, `return`, `exit`,
`exec`, `eval`, `.`/`source`, `cd`, `echo`, `read`, `wait` and `kill` are
implemented in `baash_vm`; `fg`, `bg` and `disown` are registered there only to
reject job control, and `jobs` there to list the (always empty) job table. They unwind control flow, re-enter the interpreter,
or need the descriptor table, `lseek`, termios and signal delivery, which a
`fn(host, argv) -> Status` signature cannot express. The executor consults them only when `BuiltinDef::is_implemented()` is
false, so a runtime implementation takes over silently — deliberate, but it
means whoever implements one of those in `baash-runtime` must delete the
executor's body in the same change. `trap`, by contrast, *is* implemented in
`baash-runtime`: its work is table mutation, and the execution half stays here
(see below).

**The directory stack is `ShellState::dirs`, and element 0 is the current
directory** — bash's `DIRSTACK` order, which is why `dirs` and `pushd` print it
first. `cd` rewrites element 0 (`sync`) and leaves the pushed entries alone;
`pushd` inserts at 0, `popd` removes. Paths stay lexically normalised, never
canonicalised, so a symlinked directory keeps the name the user typed. The
stack is cloned with the rest of the state, so a `( … )` cannot leak a
`pushd` or a `cd` back into its parent.

**`shopt -s autopushd` makes every `cd` leave the directory it left behind.**
After a successful `cd`, the old directory goes in at element 1 — the shape
`pushd` leaves — so `popd` walks back through the `cd`s exactly as it walks
back through `pushd`s. `cd` reads the old name *before* `enter` moves, rather
than reading `OLDPWD` afterwards, because `enter` is about to overwrite it and
because `PWD` need not have existed. A `cd` that lands where it started
(`cd .`, `cd "$PWD"`) records nothing: a duplicate entry's `popd` would not
move, and a `PROMPT_COMMAND` that normalises the directory would otherwise
grow the stack twice a prompt. `pushd` is untouched (it already leaves the old
directory at 1), the option is off by default (like zsh's `AUTO_PUSHD`: POSIX
`cd` has no such effect, and a script that `cd`s in a loop has no `popd` to
drain it), and `autopushd` is a baash extension, absent from bash — when it is
on, `$BASHOPTS` names it, the same caveat `strict_nameref` carries.

**Trap execution is a command-boundary poll.** Caught signals are blocked in the
shell thread and drained from a `signalfd` at the start of each simple command,
after a foreground child is reaped, and when the shell finishes; no native
handler exists, so nothing can touch interpreter state (§4.5). Ignored signals
are `SIG_IGN` (inherited by children, which is what `trap '' INT` promises).
`reset_signals` on a spawn plan comes from `TrapTable::caught_signals`, and
stays excluded for ignored signals. A forked child clears caught traps, keeps
ignores and unblocks the parent's reader mask. `EXIT` runs at the end of the
outermost `run_named` — inside the unwind, so `exit 42` in the handler decides
the process status — and from `Drop` for an interactive shell, whose editor loop
is outside the VM. `$?` inside `EXIT` is the pending status, every other handler
preserves `$?`, a bare `exit` in `EXIT` reuses the saved status, and a trap never
re-enters itself. `SIGINT`/`SIGQUIT` are ignored while waiting for a foreground
child, and *discarded* if they were trapped (bash's rule: `kill -INT` during
`sleep` runs no `INT` trap, while `USR1` runs afterwards).

An `INT` drained at a command boundary with **no handler** in an interactive
shell is not dropped: it sets `Interp::interrupt_pending` and the evaluator
returns `Unwind::Interrupt`, which the interactive reader absorbs as status
130. The safe points are the start of a simple command, a loop iteration, and
the point after a command's words have been expanded — never inside a built-in.
The latch is a latch, not a one-shot: `$( … )`, `eval` and `source` convert the
unwind to 130 but do not clear it, so the rest of the line cannot run as if
nothing happened, and the reader clears it (and drains any late `INT`/`QUIT`)
once the line is over. A foreground child that dies of `SIGINT` sets the same
latch in `wait_foreground_children`: the shell ignored `SIGINT` for the duration
of that wait, so the child's status is the only record that the key was pressed.
That is what makes `while true; do sleep 5; done` stop after one `Ctrl-C`
instead of spawning the next child.

**An interactive shell blocks the terminal's signals for its whole life.** The
editor turns `ISIG` off while it owns the line, but a *command* runs with the
terminal back in cooked mode — `read` and every other builtin that wants a line
needs the line discipline — so the same key is a `SIGINT` for the shell's own
process group, and the default action ended the session: an in-process command,
or the gap between a command's output and the next prompt, took the variables
and the history with it. `baash` blocks `SIGINT`/`SIGQUIT` before the first
command (`keep_the_session_through_ctrl_c`, next to the Windows console handler
that makes the same promise), and `sync_traps` keeps both in the *wanted* set
while the shell is interactive, so a `trap - INT` cannot unblock them again.
Blocked rather than `SIG_IGN`, because an ignored disposition survives `exec`
and children would stop honouring `Ctrl-C`, while the spawn path already clears
the mask. A foreground child still receives its own copy through the shared
process group; a pending untrapped `INT` is read off the `signalfd` at a
boundary and **aborts the running command** (`Unwind::Interrupt`, status 130,
session intact); a `trap` on `INT` still runs and resumes; `trap '' INT` still
ignores. A scope saves and restores this state
(`enter_scope_signals`/`leave_scope_signals`): the body of `( … )`, `$( … )` or
a pipeline stage keeps `SIGINT`/`SIGQUIT` blocked, because there is no child
process to receive them, and the mask is forced back on the way out. The state's
generation is an `Option<u64>`, so "never applied" is distinct from "the table
still has generation 0": the old plain counter let the first `sync_traps` of a
trap-less interactive shell return early, and a startup file's `$( … )` (NixOS's
`eval "$(zoxide init bash)"` is the one that found this) then left the mask
unblocked for the rest of the session — the next `Ctrl-C` in a loop killed it.

**On Windows the same promise is a latch, not a mask.** There is no `signalfd`
and no `sigprocmask`: a console delivers `CTRL_C_EVENT` to a handler on a
console-owned thread, which may do one thing — count the key in
`baash_sys::interrupt::ConsoleInterrupts` (a relaxed atomic; no allocation, no
lock, no panic) — and return `TRUE`, so `ExitProcess` does not end the session.
The Windows `SignalFd` drains one recorded event per `read()` as `SIGINT` at the
same command boundaries the Unix reader is drained at, so the untrapped `INT`
sets the same `interrupt_pending` latch, unwinds through the same
`Unwind::Interrupt`, and reports the same 130. A foreground child still receives
its own copy of the event and dies of it; the shell's wait then discards the
recorded `SIGINT`, exactly as the blocked-mask path ignores it, and the child's
`Signaled(SIGINT)` is what aborts the command. `SignalSet` is a real bitmask
(`baash-sys/src/signal_set.rs`) on both platforms: Windows has no mask to
apply, but `sync_traps` builds its wanted set from it everywhere, and a set whose
`insert` always answered `false` silently meant "no reader" — which is how the
console event used to be recorded by nothing and drained by nobody.

**An interactive shell polls its signal source where it cannot reach a
boundary.** A trap still runs only at a safe point, but two places have no
ordinary boundary and would otherwise never see an interrupt at all:

* **A loop iteration.** The top of `while`/`until`, `for`, and the C-style `for`
  drains the source every `SIGNAL_POLL_STRIDE` (256) iterations
  (`Interp::loop_interrupt`). The stride exists because a drain is a `read(2)`:
  measured at ~160 ns against a ~320 ns arithmetic iteration, so polling each
  time would nearly double a loop, while one in 256 bounds the delay to a few
  hundred interpreter steps at no measurable cost (`performance.md`,
  2026-11-24).
* **A wait inside one command.** `read` polls its descriptor and the embedded
  `sleep` waits on its worker in `baash_sys::INTERRUPT_SLICE` (20 ms) slices,
  asking `Interp::probe_interrupt` between them. `baash_utils::run_interruptible`
  may give up the wait only for an `INTERRUPTIBLE` utility — `sleep`, which
  writes nothing; a utility that writes would keep printing after the next
  prompt, and a running `uutils` body cannot be stopped.

`probe_interrupt` answers with `Interrupt`: `None` for no signal or an `INT`
the table ignores (`trap '' INT` lets the wait run on, as `SIG_IGN` does),
`Abort` for an untrapped one (taken, latch set, command abandoned with 130), and
`Trapped` for a trapped one (the wait stops, the signal stays pending so the
trap runs at the next boundary, and the line resumes). Everything the probe
reads that is not the untrapped `INT` is put back in the pending queue, so
asking is invisible to the trap table.

**An interactive shell runs a stream filter as a child; a script runs it in
process.** `baash_utils::STREAM_FILTERS` — the embedded utilities whose work is
reading stdin or a file operand to end-of-file (`cat`, `tee`, `wc`, `sort`,
`cut`, `tr`, `head`, `tail`, the hashes) — cannot be stopped in process: `read`
is a syscall nothing in the process can end, and poking the worker does not work
(a signal's `EINTR` is retried by `uutils`; Windows' `CancelSynchronousIo` does
not complete a console read — `docs/portability.md`). So when the shell is
interactive it runs one through the ordinary *external* path, as
`baash --__embedded <name> <args…>`: the child dies of the key, the pipeline
descriptors and the close-before-wait order are the external path's, and
`Signaled(SIGINT)` sets the same latch a foreground command does. A script keeps
the in-process worker — its `Ctrl-C` ends the shell — and pays no spawn per
filter. Two invariants make the child path correct and are easy to lose: the
spawn is `baash_sys::spawn` with `sigmask = empty` (an interactive shell blocks
`SIGINT`, and a child that inherits the mask ignores the key it exists to die
of), and the child receives the *whole* argv, `argv[0]` included (a uutils entry
point has `main`'s shape), or `wc -l` silently becomes `wc` and `cat file`
becomes `cat` on the console.

**A `-F` reply replaces the `COMP_WORDS` element, not the parser's word.**
bash splices `COMPREPLY` over the word delimited by `COMP_WORDBREAKS`, and
`:` is one of them, so `rsync host:src/<TAB>` replaces `src/` and keeps
`host:` — which is exactly what bash-completion's `scp`/`rsync` rules assume
when they answer with `src/alpha` and no host. `deferred_menu` therefore
narrows the replacement start to the `COMP_WORDS` element the function was
called with; it never widens it, because inside a quote the parser's insertion
point is already past the break character and readline replaces from there too.
Getting this wrong deleted the host from every `host:path` completion.

**`read` never over-reads.** A seekable descriptor is read in one chunk and
rewound by the surplus with `lseek`; a pipe is read one byte at a time because
bytes cannot be given back to it. `Interp::read_buffers` only holds a surplus
whose rewind failed, and a forked child starts with it empty. An interactive
`read` that waits for a line is interruptible: it waits in `INTERRUPT_SLICE`
slices and asks `probe_interrupt` between them, so `Ctrl-C` ends it with 130
(bash interrupts its `read` too) instead of holding the shell until a line
arrives.

**There is no job control, and that is a contract.** `bg` children are real
children remembered only by pid in `Interp::background` (pid → status, so `$!`
names the last one and `wait PID` can report a child reaped several commands
ago; a waited status is consumed, so a second `wait PID` is 127). There is no
job table, no `%N`/`%%`/`%prefix` resolution, no process-group handover and no
stopped state. `fg`, `bg` and `disown` stay registered so `type` and command
completion still find them, and running one reports `BAASH-E0302` (`CAPABILITY`)
naming the construct: `fg: job control is not implemented in this shell`,
status 1. `jobs` is the exception: its table is empty, so it prints nothing and
returns 0, which is what bash does with no jobs — and what a prompt framework
needs, because `starship_precmd` runs `jobs -p` on every prompt. A job *operand*
(`jobs %1`) and a `%` operand to `wait`/`kill` get the same `BAASH-E0302` and
status 1 (`wait: %1: job control is not implemented in this shell`), not "no
such job". The diagnostic code is `302` (`CAPABILITY`), allocated next to
`UNSUPPORTED = 301` in `baash-lang`; `PARAMETER_NULL`, which held 302, moved to
308 so the pivot's `BAASH-E0302` is unambiguous. `set -m`/`set -o monitor` is
accepted and inert — the option parses and reads back, and nothing consumes
it, so an rc file that sets it does not break. Because the
shell does not put children in their own group, `Ctrl-Z` stops the child *and*
the shell, which is bash's behaviour with `set +m`.

**A missing command still performs its redirections.** POSIX XCU 2.9.1
redirects a simple command before dispatching it, and bash keeps that order for
a name it cannot resolve: `x 2>file` creates `file` and writes the diagnostic
there, `x 2>/dev/null` is silent, and `x >file 2>&1` puts the message in
`file`. `command_not_found` used to write to the shell's own descriptor 2 with
the redirections unopened, so both idioms failed in the direction that matters
— a `2>/dev/null` guard on a command that may not exist printed the message
anyway. The simple-command path now applies the redirections around the
diagnostic (`command_not_found_redirected`); a redirection that *fails* is
reported as itself, status 1, and the name is never looked at, which is bash's
order and its status. `exec` and `command` plumbing resolve through
`run_command_direct`, whose caller has already committed the redirections, so
that path diagnoses directly.

**One foreground wait path.** `run_external`, `run_pipeline`, `eval_subshell`,
command substitution and completion capture all call
`wait_foreground_children`: it holds the `SIGINT`/`SIGQUIT` ignore across the
waits, and there is no terminal to hand over or restore. `reap_background` is
the non-blocking drain and does nothing at all when this shell has no tracked
child: `waitpid(-1)` is process-wide, and the integration tests run several
interpreters in one process.

**`<(…)` hands a path; `>(…)` is still refused.** The reading direction is
`Shell::process_substitution` in the VM: the body runs in a scope with
descriptor 1 on an unlinked file, exactly as `$(…)` does — one thread cannot
write and read a pipe at the same time, so the body finishes *before* the word
is used and the word is a file rather than a stream. The descriptor is duplicated
above fd 60 (a redirect must not be able to land on it — `exec 3< <(…)` does)
and cleared of `CLOEXEC` so that a child finds the data at `/dev/fd/N`;
`eval_node` closes it when the node that produced the word returns, which is
bash's lifetime. `>(…)` is the mirror: the word names a file the command writes,
the body is recorded with its node, and `eval_node` runs it — standard input on
the file — once that command returns, in the order the words were expanded. The
reader is not the command, so `$?` and `$PIPESTATUS` are put back after it; and
because it runs after rather than beside the writer, a command that only closes
its descriptor later, or a `exec 5> >(…)` that writes after that command has
ended, is seen by nobody. That is the price of one thread.

**`exec` is a real `execve`.** `baash_sys::exec(plan)` replaces the process; the
VM maps its `io::Error` to 127/126 and exits. See the `baash-sys` section for why
a failed `exec` is not a rollback.

**The VM owns `PWD`/`OLDPWD` around `baash_sys::chdir`.** Descriptors saved while
a built-in's redirects are applied are `CLOEXEC` copies above fd 20, so a child
spawned from inside a redirected built-in cannot inherit the shell's saved copy.

**Fragments go through `baash_syntax::parse_word`.** `[[ ]]` operands, `case`
patterns and the `$…` constructs in a here-document body are single words, so
they use the real front end with caller-relative spans. (An earlier revision
synthesised `": <fragment>"` and took `words[1]`; that is gone.)

**`[[ … ]]`'s operator tables are the grammar, not a hint.** `tree::words`'
`unary_operator` and `binary_operator` decide whether a word is an operator or
an operand, so a word missing from the binary table is an operand: `[[ a -nt b ]]`
was a *parse* error (`BAASH-E0204`), the whole conditional rejected before any
command reached it, while `[ a -nt b ]` worked. `-nt`, `-ot` and `-ef` are in it
now and answered by `baash_runtime::filecmp`. `baash_syntax`'s
`is_test_operator` is a *different* list — it places the operator slot for
completion and already had all three — so the two tables are not the same table
and both must be kept.

The same disease has a second half, and the *unary* table fails in two
directions. A word in `unary_operator` with no arm in `unary_test` is a parse
error, not a false answer: `-O`, `-G`, `-N`, `-u`, `-g`, `-k` and `-t` were all
rejected that way while `test -O file` answered. A word missing from the table
is worse, because it is read as an *operand*: `[[ -R r ]]` was "unexpected
token". Both sides are closed now. `baash_runtime::filetest` holds the
predicates for the two commands, as `filecmp` does for the three that compare a
pair of paths, and `-t` reads its operand with `legal_number` rather than with
`-eq`'s arithmetic parser, because bash answers `[[ -t 0+1 ]]` with "integer
expected" instead of 1. Two consequences worth knowing: the validation pass does
not expand operands, so an arm that *reads* one (`-t`'s number) must guard on
`self.validate` and accept the shape, exactly as `compare` does for `-eq`; and
the four special file types follow a symlink, as `test` always did and
`[[ ]]` did not (it asked `symlink_metadata`), so `[[ -p link-to-a-fifo ]]` is
now true.

**Here-document body expansion lives here**, as a double-quote-like scanner, and
is a candidate to move into `baash-lang` once a here-doc body has a word model.

**`$?`, `$-`, `$$`, `$!` are cached** and refreshed at command boundaries,
because `Vars::get(&self)` cannot compute them. A runtime-owned `special()`
accessor would remove the bookkeeping.

**A forked child leaves through `baash_sys::exit_child(status)`**, never
`std::process::exit`: the latter runs libc `atexit` handlers inside a forked
child. `fork_child_status(f: impl FnOnce() -> i32)` does this for you.

**Status precedence**: an explicit exit request outranks the POSIX §2.8.1
consequence table — `exit 7` is 7, not 1.

**`pipefail` takes the *rightmost* failing status**, and is sampled at pipeline
start (DESIGN §2).

**Arrays are executed here.** The parser's `ArrayElement`s reach the executor
through `AssignmentAction`; `exec_simple` keeps declaration-command literals on
an `Interp` side channel (`ArrayLiteral`, keyed by the placeholder text) so
`local`/`declare` can apply `-a`/`-A` first. `Interp` also implements
`baash_lang::Vars::array` (a view over `VarValue`) and
`ShellHost::unset_array_element`, and its arithmetic `IntVars` exposes element
lvalues, so `(( a[99]=1 ))` and `${a[i+1]}` share one evaluator. A variable
whose value is not a number is recursively evaluated as an expression, bounded
by `MAX_RECURSION`.

Deferred, and listed in `baash_vm::tree`'s `# Deferred`: `select`, `time`,
`coproc`, `set -u`/nounset, `$LINENO`/`$RANDOM`/`$SECONDS`/`$PIPESTATUS`,
`command`/`type`/`hash`/`builtin`, `getopts`, aliases, `mapfile`/`readarray`,
pattern parameter operators, `[[ =~ ]]`, `>(…)`, `~user`, and
`set -x`. An executable text file without a shebang is reported as 126 instead
of being retried as a shell script (POSIX requires the retry), which is what
blocks the three `$REPO_ROOT/spec/testdata/*.sh` trap cases.

**Platform constants come from `baash-sys`.** `baash_sys::{flags, SIGPIPE, c_int,
mode_t}` are re-exported so no other crate needs `libc`; `baash-vm` has no `libc`
dependency, which keeps "only `baash-sys` touches the platform" true.

---

## baash-repl

**The editor takes bytes and a `Terminal`; it does not know about the shell.**
`baash-repl` depends on `baash-lang` for the one prompt expander
(`baash_lang::prompt`) and on `baash-runtime` for exactly one *type*: the history
ring, re-exported as `baash_repl::History`, so the editor's Up/Down and the
`history`/`fc` built-ins cannot drift apart. It still does not depend on an
interpreter or parser crate — not even `baash-syntax` — and it constructs its own
`History::new()` in tests. Two traits carry everything else it needs from
above:

```rust
pub trait Terminal {                       // the pty wave implements these five
    fn read_byte(&mut self) -> io::Result<Option<u8>>;
    fn write_all(&mut self, bytes: &[u8]) -> io::Result<()>;
    fn size(&mut self) -> Size;            // Size { columns, rows }
    fn enter_raw(&mut self) -> io::Result<()>;
    fn leave_raw(&mut self) -> io::Result<()>;
    // Three more, with defaults: `read_byte_timeout` (`Ok(None)` = no byte,
    // no promise), `reports_cursor_position` (false unless the terminal says
    // otherwise) and `supports_control_sequences` (true unless the terminal is
    // `TERM=dumb`).
}

pub trait Syntax {
    fn needs_more_input(&self, line: &[u8]) -> bool;
    fn check(&self, line: &[u8]) -> Option<LineError>;   // default: None
}

pub struct LineError { pub span: Range<usize>, pub message: String }
```

`RealTerminal` opens `/dev/tty` (falling back to stdio) and uses
`baash_sys::RawMode` plus `window_size_fd`, because `baash_sys::window_size()` is
wired to stdout. A pty harness needs only those five methods; no editor change.

**A line is read with bracketed paste on.** `enter_raw` writes
`\x1b[?2004h` after the termios switch and `leave_raw` writes `\x1b[?2004l`
before restoring it, so a pasted newline reaches the decoder inside
`Code::Paste` instead of being read as Enter — otherwise the first line of a
pasted script runs while the rest is still arriving — and a command started
from the line never inherits the wrapper. A terminal that ignores the sequence
still works; the paste is then unbracketed, which is the behaviour before the
mode was requested. Focus reporting (`?1004h`/`?1004l`) is enabled for the
same window: `ESC [ I` repaints the frame (another window may have painted
over it) and `ESC [ O` leaves it alone. The Windows console has no such
protocols: its paste goes into the input buffer, where the shell only sees the
resulting keystrokes, and it has no focus sequence at all.

**A paste that is data is quoted, and one paste is one undo step.** A bracketed
paste is bytes copied from somewhere else, and the shell reads bytes as syntax:
pasting `https://…/watch?v=abc&t=10` used to run the URL's command in the
background and leave `t=10` as an assignment, `?q=$USER` expanded a variable,
and a backtick in a query string ran what was inside it. `paste::quoted` wraps a
paste in one pair of single quotes when the parse would otherwise change, and
the rule is deliberately narrow: **no newline** (a pasted script is commands),
not already one quoted word, and then either no whitespace plus a byte that
changes the parse (`& ; | ( ) < > $ ` \ " ' !`, or a leading `#`) — or
whitespace plus a path shape (`/`, `~`, `./`, `../`). Whitespace alone is never
a reason, so a pasted pipeline is still a pipeline; `*.rs` and `~/src` lex as
one plain word and keep their expansion. The wrapping is per quote context,
which the completer answers (`Completer::quote_context`, one lex of the line
the editor already has): inside `'…'` only the quote itself is escaped (the
`'\''` repair — without it, pasting `don't` leaves an unterminated string),
inside `"…"` only `$ ` \ " !` are, and a bare word is wrapped whole. A paste
that already arrives as one quoted word is left alone at a bare cursor, but not
inside the user's own quotes, where the same bytes are literal data.

**A pasted block is a multiline edit, and nothing in a paste submits.** A
terminal brackets a paste, so a newline inside it reaches the buffer as a row
rather than as `Enter`: pasting a script cannot run it, and the user presses
`Enter` once at the end. The block is painted as the multiline buffer it is —
its inner rows carry the `PS2` prompt, the way a typed continuation does —
while every line stays editable, which is the difference from a typed
continuation (that one commits its earlier lines as it goes). Line endings are
normalised first (`paste::normalise`): `\r\n` and a lone `\r` become `\n`, since
a carriage return that reaches the line is a `^M` inside the word and silently
part of the argument; every other byte, escapes included, is inserted exactly as
copied. One trailing newline is dropped — copying a line usually takes its
terminator, and a block ending in an empty row makes `Enter` run on nothing. A
recalled history entry that spans lines is *not* a pasted block: readline paints
those as plain rows, without a `PS2` on each line.

The guess is cheap to reverse, which is what makes it acceptable to make: the
first `Backspace` after a quoted paste deletes both quotes and leaves the text,
and the editor's undo history (`undo.rs`, `Ctrl-Z`/`Ctrl-_`, `Ctrl-Shift-Z`)
records **one step per paste** — a run of typed characters is one step, every
other edit its own. The history is a bounded stack of `Line::snapshot`s (64
steps, 8 MiB of text), reset at every prompt so an undo never reaches into the
previous command or into the scrollback. `fish` chose the opposite default
(`fish-shell#2188`, closed as a duplicate): it never quotes, and relies on one
`Ctrl-Z` undoing the whole paste, which is the mechanism copied here.

**A key is a code and its modifiers.** `Key { code: Code, mods: Modifiers }`
replaces the old one-variant-per-combination enum: `Modifiers` is a bit set
with the kitty keyboard protocol's values (shift 1, alt 2, ctrl 4, super 8,
hyper 16, meta 32, caps lock 64, num lock 128), and `Code` is what was pressed
— `Char`, `Byte`, `Enter`, `Tab`, `Backspace`, `Delete`, `Esc`, the arrows,
`Home`/`End`, `Paste`, `FocusIn`/`FocusOut`, `MouseLeft`, `Unknown`. The legacy
control bytes decode through the standard table (`0x12` is
`(Code::Char('r'), Modifiers::CTRL)`), so a binding is written once and the
same key arrives from the legacy encoding, from `CSI code ; mods u` (kitty,
including its `code:shifted:base` subfields, of which only the code is used),
from `CSI 1 ; mods A` (modified arrows/Home/End), from `CSI 3 ; 5 ~` (modified
Delete) and from xterm's `CSI 27 ; mods ; code ~` (`modifyOtherKeys`).

**A lock key is not part of a binding.** The kitty protocol reports Caps Lock
and Num Lock in the same modifier field as Ctrl and Alt, so ghostty sends
`Ctrl-D` as `CSI 100 ; 5 u` with the locks off and `CSI 100 ; 133 u` with Num
Lock on. `Modifiers::binding()` drops those two bits before a binding is
matched (`is_text()` already ignored them); the decoder still records them,
because they are what the terminal said. Matching the raw bits made every
modified binding depend on a lock key: `Ctrl-D` and `Alt-B` did nothing while
plain typing kept working, which is how it was noticed.

**A terminal reply is not a key.** `ESC ]` on the input side is the terminal
answering a question — the background colour the prompt asks for, and whatever
a command asks for while it runs. The decoder consumes the payload and its
`BEL` or `ESC \` terminator and reports an unknown event, waiting at most
150 ms, and only reads it as a reply when the code after `ESC ]` is numeric,
so Alt-`]` from a keyboard is still a key. Without that, a reply that missed
its query's wait decoded as Alt-`]` plus text: the line held `11;rgb:…` while
looking empty, and `Ctrl-D` deleted instead of ending the session.

**The line asks for unambiguous keys and gives them back.** While a line is
read, `RealTerminal::enter_raw` writes `baash_sys::osc::KEYBOARD_ENABLE`
(`CSI = 1 u`, kitty's `disambiguate` flag) and
`MODIFY_OTHER_KEYS_ENABLE` (`CSI > 4 ; 1 m`, xterm level 1);
`leave_raw` writes the two matching disables before restoring the terminal, so
a command does not inherit either mode. Both writes are best-effort and are
skipped for `TERM=dumb`. A terminal that implements neither keeps sending the
legacy bytes, which still decode; the ambiguity the mode removes is what
`Ctrl-I` vs `Tab` and `Ctrl-M` vs Enter were. Release and repeat reports are
not requested; a release that arrives anyway is dropped without consuming the
next key. Windows never requests them: its console hands over key events, not
bytes.

**The prompt asks where the cursor is before painting.** A child can leave the
cursor mid-line (`printf x`), and a frame anchors at column 0, so `read_line`
writes `ESC [ 6 n` and waits at most 50 ms for `ESC [ row ; col R`; a column
other than 1 writes `\r\n` first. The wait reads ahead, so a keystroke that
arrives meanwhile is pushed back into the decoder — and the loop checks
`Decoder::has_pending()` before waiting on the terminal, or those bytes would
sit there until the user typed again. A terminal that does not answer pays the
50 ms and keeps the old behaviour; `TERM=dumb` is never asked, and the Windows
console reports no position at all.

**A resize is an input event.** `Terminal::await_input` returns
`Input::Resize` when the window changed, with no byte consumed: Unix waits for
`SIGWINCH` alongside the keyboard and the watch in one `poll_fn`, and the
handler is reset by `exec` so children inherit nothing; the Windows console
has no event, so `WaitForSingleObject` with a 250 ms deadline lets the idle
prompt compare the window size with its last sample. The editor then drops the
frame's anchor and paints again; the renderer reads the size on every frame, so
the new geometry needs no plumbing.

**A live prompt may have two descriptors, and only one of them is the
filesystem.** `Terminal::set_watch` arms the directory watch; `set_wake` arms a
descriptor that goes ready when the prompt has news that is not a filesystem
event (its git counters arrive from a worker). Both report `Input::Watch`,
because the editor's response is the same — ask `LivePrompt::refresh` and
repaint if the bytes changed — and `refresh` is what drains whichever queue
spoke. The wake channel is optional on both sides: a terminal that ignores it, a
prompt without one, and a pipe that could not be created all fall back to the
one-second backstop, which stays exactly as it was.

**`Ctrl-L` clears without losing the output.** It writes `CSI rows S` (ECMA-48
Scroll Up) before `CSI H CSI 2 J`: the scroll moves the page's text into the
terminal's scrollback, and only then is the viewport erased. The count is the
terminal's rows, read from `Terminal::size`, so a terminal with no `SU` support
ignores the first sequence and clears exactly as before.

**The palette is chosen once from the terminal's own answer.**
`RealTerminal::background_is_light` asks OSC 11 before the first prompt
(100 ms bound) and caches the answer, including "asked and got nothing"; the
reply is parsed by `baash_sys::osc::background_is_light`. The shell turns it
into `Theme::LIGHT`/`DARK` and passes it to `PromptState::arm`, whose third
argument is `light` because the stock prompt's bright cyan and yellow are
invisible on white and become dark magenta. A terminal that does not answer
(the Windows console, `TERM=dumb`, a terminal that ignores the query) keeps the
dark palette. By the time this is read it is historical: there is no
theme-change subscription, so a live change is picked up at the next restart.

**Click-to-move is a cursor move with no key behind it.** The terminal sends
`Code::MouseLeft { column, row }` (SGR mouse, one-based) only because the
prompt-start mark asks for `click_events=1`. The editor maps it through two
recorded facts: `prompt_row`, from the cursor-position report that started the
line, and `Renderer::prompt_cells`, the cells the prompt took in the last frame
(wrapped rows counted as a strip). The offset into the editable line is
`row_offset * columns + column - 1 - prompt_cells`. Without a cursor-position
report the mapping is refused, not approximated; a release, a modified button
and a scroll wheel are unknown keys.

**The terminal owns the clipboard.** `Ctrl-X` writes OSC 52 with the current
line, base64-encoded so a newline or a control byte cannot end the sequence
early. Everything that is a protocol announcement rather than text — the
preamble, the prompt marks, the command marks and the clipboard — is gated by
`Terminal::supports_control_sequences`, which is `!TERM=dumb` on Unix and
`true` on the console; a dumb terminal shows those bytes as garbage.

**`ShellCompletion` is the per-read shell seam, and it may answer later.**
The editor still borrows one `&dyn Completer` for its whole life, but a
completion function needs the interpreter, which the loop owns, so
`Editor::read_line_with_shell(live, Some(hook))` lends a `&mut dyn
ShellCompletion` for exactly one line. On Tab the editor calls
`ShellCompletion::begin`; `ShellCompletionState::Ready(None)` means "no source
here has an answer, the data engine should" (a missing or failing function also
ends there), and `Ready(Some(ShellMenu))` is the menu. `Pending` is the new
third answer: the hook started work that is not ready — an external carapace
process — and the editor keeps reading keys while it polls
`ShellCompletion::poll` from the wait loop. Any key that changes the line calls
`ShellCompletion::cancel` and is processed normally; the result is never for a
stale line. `Enter` is the exception: it is ordered behind the answer, because
bash's completion is synchronous and a fast Tab-Enter must run the completed
line, so the editor keeps the hook alive, paints the answer, and then processes
the key (a unique match is inserted and submitted; an opened menu takes the
`Enter` as its selection). `Config::submit_wait` backstops a hook that never
answers, after which the line is submitted as typed. `poll` must not block,
`cancel` must release the process, and the default `begin` wraps the synchronous
`complete`, so a hook with nothing asynchronous to do is unchanged.

While a completion is pending, `Terminal::await_input_timeout` bounds the wait
so the loop can poll; it returns the new `Input::Timeout` when the bound
elapses. `await_input` keeps its one-second backstop and turns it into
`Input::Watch`, so the idle prompt is unchanged. `ShellMenu { menu, output }`
is still how a hook answers: `output` is what the function wrote on stdout and
stderr (a failed run's bytes included), and the editor erases the frame with
`Renderer::clear_frame`, writes the output where the frame was and paints the
prompt, line and menu below it, which is bash's order.
`Editor::step` and `read_line` take no hook and are the plain editor.

**Continuation and the hint both go through `Syntax`, implemented in the
binary** with `baash_syntax::parse_bytes`. `needs_more_input` answers the
two-state question the buffer has to ask on Enter; `check` answers the third
state — *invalid* — for the hint painted under the line while it is typed. It
reports only `ParseOutcome::Failed`, so `if x; then` and an unclosed quote stay
silent: a message that flashed on every keystroke would teach the user to ignore
it. `baash` checks the **whole logical buffer**, not the live segment, because a
continuation line parsed alone (`fi`) is an error in isolation and fine in
context; the editor maps the span into the editable segment's coordinates and
drops the underline — keeping the message — when the span names an earlier line.
The trait is still thin enough to have a visible cost: it can say "more input"
but not "incomplete, and now the user wants to stop", so Ctrl-D on an empty
`PS2` line abandons the command instead of reporting the syntax error the way
bash does. Reporting that would be a call site for `check`, not a new method.

**The hint is one row of the frame, below the line and above the menu**, and
it is measured with the rest before anything is painted, so the menu gets the
rows that are left (`Frame::height`). The rejected span is painted underlined
bright red when colour is on; without colour the message alone remains, because
the message is the part that says what is wrong. A watcher repaint and every
keystroke recompute it, so a corrected line loses the hint with the next frame.

**Raw mode is held only while `read_line` runs**, so a child command runs with
the terminal cooked. Without job control that also means `Ctrl-Z` reaches the
whole foreground process group, shell included.

**Key semantics**: the first TAB inserts the candidates' longest common prefix
when it extends the typed word, and otherwise opens the menu; the second TAB
opens the menu even when there was no further prefix to add. Inside the menu
TAB and Shift-Tab cycle (so do Up/Down and Ctrl-P/Ctrl-N), Enter inserts the
selection, and Esc closes. This supersedes the earlier "TAB accepts" rule: a
pager whose Tab both advances and inserts is readline's menu-complete, not
fish's behaviour. One candidate is inserted through `Menu::apply` without
opening a menu at all. Ghost text comes from history and is accepted with Right
or End; Esc dismisses it for the current line, and any edit brings it back.

**`shopt autosuggest` is the ghost text's switch, and the editor is told, not
consulted.** The option is a baash extension in the `shopt` table and is off
there — a script never reaches the editor, so its `$BASHOPTS` stays the list
bash prints. The binary turns it on for an interactive shell *before* the
startup files run (`main.rs`'s `shell()`), which is what lets a `config.sh` say
`shopt -u autosuggest` and have it stick, and `read_command` hands the value to
`Editor::set_auto_suggest` before each read, because the editor borrows no shell
state. Off means no ghost in the frame and nothing for the accept keys to
insert: `Right`/`End`/`Ctrl-F`/`Ctrl-E` past the end of the line are plain
movement again. The interactive default is the binary's, not the table's, so
`shopt -q autosuggest` is 1 in a non-interactive shell and 0 in an interactive
one — the split `histexpand` has, for the same reason.

**Tab is the completer's move and never an accept, ghost or not.** The ghost is
painted after the cursor and the accept keys read it; `Tab` reads the completer,
so `cd su<Tab>` with `re-thing` showing completes the directory (`cd sub/`) and
splices nothing from history. When the completer has nothing at all — the ghost
is then the only text after the cursor — Tab rings the bell and leaves the line
as typed: falling back to the ghost would make Tab an accept key after all.
The completed line usually stops being a prefix of the history entry, which is
why the ghost vanishes with it; when it still is one (a completed file whose
name the entry continues), the frame shows a *new* suggestion for the new line,
which is a hint, not an insertion. `tests/interactive_complete.rs` pins the
product path and `baash-repl`'s editor tests pin the rule.

The menu is columnar: entries are packed into as many columns as the terminal
width allows, descriptions start at one column across rows, and a narrow
terminal degrades to one column rather than wrapping. A cell wider than its
column is cut and ends in `…` (`display::clip`, which spends one cell on the
marker), because a row that stops at the margin reads exactly like a name that
ends there: `[Blue Archive OST] Burning Love ｜ Extended Versi` was reported as
a chopped-up file name. It is painted
*below* the line and the cursor is put back on the line; scrolling within the
menu is by row and keeps the selected cell visible. At a blank command word
history contributes whole previous commands (newest first, fuzzy-ranked like
every other source), which is the fzf-like history picker; once a command word
exists only its words are candidates.

**A frame must fit on the screen, and the cursor ends up on the line.**
The renderer repaints the whole edit region — prompt, line, ghost text, menu —
by moving back to the region's first row, erasing to the end of the screen and
drawing again. That works because each frame is measured before it is painted:
`Frame::height` runs the same wrapping code and reports the rows the prompt,
line and ghost text need, and the editor gives the menu only `TERM_ROWS - that`
rows (dropping the ghost text, then the menu, when a short screen has no room).
A frame taller than the terminal would scroll its own first row out of reach,
and the next repaint would then start below the frame and paint a second prompt
under it — the editor must move the cursor *up* to the line, never down past
the last painted row, for the same reason. Regions taller than the screen (a
line or `PS1` longer than the terminal) are still painted, with the top
scrolled away; that is the one case that needs a viewport rather than a frame.

**The editor paints a rendered prompt; it does not expand one.**
`baash_repl::Prompt` holds two `baash_lang::prompt::ExpandedPrompt`s (built by the
shell with `Prompt::from_expanded`, or by `Prompt::new`/`from_template` for a
caller with no interpreter), and `Frame::prompt` carries their non-printing
ranges so `paint_prompt` writes hidden stretches without advancing the column.
`Editor::set_prompt(Prompt)` is called by the binary before *each* line, which
is what makes a `PS1` from an rc file, from the environment or from the command
just run take effect at the next prompt. There is no `set_cwd`: `PS1`'s `\w`
follows `$PWD` because the shell re-renders, not because the editor patches a
field. The editor *borrows* history through `Config`: the binary takes the ring
out of `ShellState`, hands it to the editor, swaps it back for the duration of
each command (and around `PROMPT_COMMAND`), and the editor's `finish` saves it
on exit.

**`Editor::set_initial_line(&[u8])` is the `histverify` seam.** It seeds the
next `read_line` buffer with the expanded command and puts the cursor at the
end; the prompt is the one already rendered, so the shell does not re-render
`PS1` or run `PROMPT_COMMAND` for the review prompt (bash 5.3.20, measured).
The line is submitted and recorded by the normal Enter path.

**`Ctrl-R` is the full-screen picker (`baash-picker`), not a prompt swap.** The
editor holds `Option<Picker>`; while it is `Some` the editor owns the terminal's
alternate screen and `draw` hands every repaint to `Picker::frame` instead of
the frame renderer. The query is typed on the top row, the ranked matches fill
the screen, and a count of `matches/candidates` is pinned to the last row.

The interaction is the one bash's `Ctrl-R` is *not*:

| key | what it does |
|---|---|
| text, `Backspace`, `Ctrl-W`, `Ctrl-U` | the query |
| `Up`/`Ctrl-P`, `Down`/`Ctrl-N`/`Ctrl-R` | the selection (clamped, not wrapped) |
| `PageUp`/`Ctrl-B`, `PageDown`/`Ctrl-F` | a screenful |
| `Home`, `End` | the first, the last |
| `Enter`, `Tab` | **accept into the line** — it does *not* run |
| `Esc`, `Ctrl-G` | leave the line as it was |
| `Ctrl-C` | `ReadResult::Interrupted` |
| `Ctrl-Z` | one step, so it puts back the line the picker opened from |

`Ctrl-R` still means "next older match" inside the picker, which is what makes
the muscle memory keep working: it is a step down the list. Accepting is the
deliberate difference from readline: the picker chooses *text for the line*, and
the user presses `Enter` again to run it, so an accidental `Enter` cannot run a
command that was only being looked at.

The picker's candidates are `History::pool(PICKER_DEPTH)`: the session ring plus
the newest database rows, de-duplicated by text, newest first. An empty query
therefore lists the caller's order, and a tie in the fuzzy score keeps it. A
continuation line never opens the picker — earlier lines are already scrollback.

Deferred, with the list maintained at the top of `crates/baash-repl/src/lib.rs`:
vi mode, multi-column menus, a `poll(2)` key timeout (a lone Esc is only
distinguishable at end of input), `SIGWINCH` reflow, mouse, incremental/semantic
highlighting, and a preview pane for the picker.
History expansion itself is the binary's (`baash_lang::histexpand`); the editor
only supplies the `set_initial_line` prefill used by `histverify`. The ring's
`HISTCONTROL`/`HISTSIZE` policies are wired in `baash-runtime`; the pty tests are
`crates/baash/tests/interactive_signals.rs`, `interactive_history.rs`,
`interactive_history_expansion.rs` and `interactive_prompt.rs`.

---

## baash-picker

**One screen, two callers, no terminal.** `baash-picker` owns the full-screen
fuzzy picker: `Ctrl-R` in the editor and the `baashzf` builtin. It is a leaf
crate — `nucleo-matcher` and `unicode-width`, nothing else — because both
callers sit on opposite sides of the line editor and duplicating the screen
would let the two drift. It never touches a terminal: `Picker::frame` returns
the bytes of one screen and the caller writes them.

```rust
let mut picker = Picker::new(prompt, lines);   // lines in the caller's order
picker.act(Action::Insert(b"gco".to_vec()));   // -> Outcome::Continue
picker.act(Action::Down);                      // -> Outcome::Continue
picker.act(Action::Accept);                    // -> Outcome::Accept
picker.selected();                             // Option<&[u8]>, byte for byte
picker.frame(columns, rows, color);            // the whole screen, as bytes
```

**Keys are semantic, not bytes.** `Action` is what a key *means*
(`Insert`, `Backspace`, `KillWord`, `Clear`, `Down`, `Up`, `PageDown`,
`PageUp`, `First`, `Last`, `Accept`, `Cancel`). The editor maps its decoded
`Key` onto it — it has the kitty and `modifyOtherKeys` encodings, because a
line needs to tell `Ctrl-I` from `Tab` — and `Decoder` maps the legacy bytes a
console sends onto the same set, for a caller that owns the screen and asked for
nothing. So the two cannot disagree about what `Ctrl-P` does, only about how it
arrives.

**Matching is fzf-shaped and bounded.** The query splits on spaces into terms,
every term must match the candidate as a *subsequence* (`gco` finds
`git checkout`), the scores add up, and case is smart — a lowercase term
matches any case, a term with an uppercase letter in it matches case only
(`nucleo`'s own rule, tested in `pick.rs`). The **greedy** matcher
does the work for the reason the completion menu uses it: version 0.3.1's
optimal matcher panics on ordinary ASCII subsequences. Ties keep the caller's
order, and a stable sort is what makes that true.

Matched *positions* are not stored on a hit. A picker may hold a hundred
thousand candidates and only a screenful is painted, so storing the positions
would allocate once per candidate per keystroke; `Picker::positions(row)`
recomputes them for the rows about to be painted. Measured on release, a
keystroke over 200 000 candidates costs 1–3.4 ms and over 20 000 costs under
0.5 ms (`docs/performance.md`).

**The screen is painted whole, from the top-left corner.** `ESC [ H`, one row at
a time with `ESC [ K`, the count pinned with `ESC [ ROWS ; 1 H`, then the cursor
back on the query with `ESC [ 1 ; COL H`. No partial repaint, no remembered
geometry, no `Renderer`. `Picker::frame` also records the height it pinned so
`PageUp`/`PageDown` move by what was last painted. Rows are one candidate each,
cut to the terminal width and ending in `…` when they do not fit, so a cut name
is not read as a short one; a candidate that contains a newline (a pasted
block) or a control byte is flattened to one row, because a row is the unit the
arithmetic is built on.

---

## baash-pattern

One matcher for every pattern in the shell: `${x#pat}`, `${x%pat}`, `case`,
`[[ x == pat ]]`, extglob, `${x/pat/rep}` and globbing (DESIGN §4.8).

```rust
pub struct Flags { pub extglob: bool, pub nocasematch: bool, pub pathname: bool }
pub fn matches(pattern: &[u8], text: &[u8], flags: Flags) -> bool;
pub fn prefix_end(pattern: &[u8], text: &[u8], longest: bool, flags: Flags) -> Option<usize>;
pub fn suffix_start(pattern: &[u8], text: &[u8], longest: bool, flags: Flags) -> Option<usize>;
pub struct Pattern;   // compile once, match many; for glob loops
```

`matches` is anchored at both ends. `Some(0)` / `Some(len)` are real empty
matches; `None` is no match. Parsing is total — a malformed pattern is literal
text, so a `case` pattern can never fail to compile.

**Algorithm**: pattern → AST → Thompson NFA simulated as a set of states per
text position, so it never backtracks. O(n·m) without `!(…)`, O(n²·m) worst
case with it. bash's own matcher is exponential (`a*a*a*a*b` hangs it); this one
is not, and there is a watchdog test to keep it that way.

**Wiring rules the caller must get right** (each verified against bash 5.3.20,
and each is surprising):

- `[[ x == pat ]]` matches with **extglob semantics even when `shopt -u
  extglob`**; `case` and `${…}` honour the option. Pass `extglob: true`
  unconditionally for `[[ == ]]`.
- `shopt -s nocasematch` affects `case`, `[[ ]]` and `${x/pat/rep}` but **not**
  `${x#pat}`/`${x%pat}`. Pass `nocasematch: false` for the four strip
  operators. Pathname expansion uses `nocaseglob`, which is a different flag.
- `${x/pat/rep}` takes the **longest** match at the leftmost position:
  `prefix_end(…, longest: true)` on the tail, offset added back. The empty-match
  policy (`${x//""/X}` unchanged, `${x/#/X}` prepends) lives in the
  substitution loop, not here.
- Globbing compiles one `Pattern` per pattern and matches per path component
  with `pathname: true`; dotfile rules, `globstar`, `nullglob` and sorting
  belong to the caller.
- There is no quote-mask API: a caller holding a per-byte quoting mask must
  convert quoted bytes to backslash escapes (a quoted backslash becomes `\\`).

Documented deviations: POSIX classes are ASCII-only (locale independence, unlike
glibc); `[[.ch.]]`/`[[=a=]]` are ordinary bracket members; bash's
`*@()`-matches-nothing quirk is not reproduced (we implement the compositional
meaning); malformed extglob groups degrade to literal text; nesting is capped at
128.

### baash-runtime additions (built-in cluster)

- `AliasTable` lives in `ShellState`; a fork copies it and `exec` does not.
- `CommandKind { Alias, Keyword, Function, Builtin(Tier), External }`,
  `CommandInfo`, and `ResolveQuery { all, skip_functions, files_only,
  classify, default_path, fresh }` with `EXECUTION`/`CLASSIFY` presets.
- Five defaulted `ShellHost` seams: `resolve_command`, `run_builtin_direct`,
  `run_command_direct`, `unset_function`, `function_source`. Anything that
  answers "what would run" must go through these, so `type`, `command -v` and
  execution cannot disagree.
- `ShellError::reached_via_wrapper` plus `codes::NOT_FOUND` (511): a failing
  special built-in reached through `command`/`builtin` must not exit the shell
  (POSIX §2.8.1 note 1).
- `OPTIND` is initialised to 1 by the VM at startup; assigning to it is
  getopts' reset signal, which is why `Vars::optind_writes` exists.

### baash-sys: `Regex` (POSIX ERE)

### baash-sys: `Regex` and `Cache` (POSIX ERE)

`baash_sys::{Engine, Regex, RegexError, CaptureRanges, Cache}`, module `regex`,
compiled on every target. Two engines are compiled in, and the engine is a
**value**, not process-global state, so two interpreters in one process may use
different ones:

- **`Engine::System`** — the platform's `regcomp`/`regexec` (glibc on Linux),
  which is literally what bash links. Default on Unix; unavailable on Windows,
  which has no `regcomp`.
- **`Engine::Minrx`** — [MinRX][minrx], a small BSD-2-Clause POSIX ERE engine
  vendored by `minrx-sys` and compiled by `cc` on every target. The only engine
  on Windows, and what `Engine::default()` returns there — no flag, no
  `BAASH_REGEX_ENGINE`, no configuration file: a bare `baash.exe` compiles
  `=~` with MinRX. On Unix it is the opt-in alternative, `--regex-engine minrx`
  (or `BAASH_REGEX_ENGINE=minrx`).

The conformance target is bash, and bash uses the platform engine: POSIX
leftmost-**longest** matching (`[[ "abcd" =~ (ab|abcd) ]]` yields `abcd`, where
a Perl-style engine yields `ab`), `{n,m}` parsing, and the same rejection
messages for invalid patterns. That is why `Engine::System` is the default where
it exists. MinRX was measured on a 234-case differential corpus against glibc:
202 agree, and the 32 that do not are backreferences (`\1` is a literal `1`),
`{,n}` (rejected rather than an interval), and nested-capture tie-breaks (a
different, still valid, group extent). No bash-completion pattern in the corpus
differs except one capture slot; the one pattern glibc treats as having a stray
literal `)` compiles on both engines.

```rust
Engine::default(), Engine::ALL, Engine::name(), Engine::from_name(&str),
Engine::is_available();
Regex::new(pattern: &[u8]) -> Result<Regex, RegexError>;         // Engine::default()
Regex::new_icase(pattern: &[u8]) -> Result<Regex, RegexError>;
Regex::with_engine(engine, pattern: &[u8], icase: bool) -> Result<Regex, RegexError>;
Regex::engine(&self) -> Engine;
Regex::group_count(&self) -> usize;                               // true count, uncapped
regex::MAX_PATTERN: usize = 64 * 1024;                            // refused above this
Regex::captures(&self, text: &[u8]) -> Option<CaptureRanges>;
Regex::try_captures(&self, text: &[u8]) -> Result<Option<CaptureRanges>, RegexError>;

Cache::new(engine), Cache::engine(), Cache::set_engine(engine), Cache::clear();
Cache::captures(&mut self, pattern: &[u8], icase: bool, text: &[u8])
    -> Result<Option<CaptureRanges>, RegexError>;
```

Contract points that the caller must honour:

- **Byte offsets.** Index 0 is the whole match, one slot per group, `None` for a
  group that did not participate. `BASH_REMATCH` is built from exactly
  `captures().len()` entries, `None` becomes the empty string, and a failed
  match **clears** the array (bash does; leaving the previous match is a bug).
- **`nocasematch` is the engine's case flag** (`new_icase`, or `icase: true`),
  not case folding of the subject: the flag also folds
  `[[:upper:]]`/`[[:lower:]]`, which lowercasing does not.
- **`MAX_GROUPS` is 64 slots** (whole match + 63 groups); longer patterns
  truncate rather than error, and `group_count()` still reports the truth.
- **`MAX_PATTERN` is 64 KiB**; a larger pattern is `RegexError::TooLarge`
  without being compiled, which bounds both the engine's compile and the cache
  (16 entries × the limit). bash has no such limit: this is a deliberate
  divergence for a runaway generated pattern, and the diagnostic names the
  bound.
- **NUL is engine-dependent.** The system engine takes C strings, so a pattern
  containing NUL is `RegexError::NulInPattern` and a subject containing NUL
  makes `captures` give up with `None` while `try_captures` reports
  `NulInText`. MinRX takes lengths and searches the bytes. Shell text cannot
  hold a NUL, so this only affects a direct caller.
- **No `REG_NEWLINE`** (bash passes none): `^`/`$` anchor at subject ends, `.`
  matches newline, `[^x]` matches newline. Both engines are configured this
  way.
- **Locale**: classes and collation come from the process locale, and Rust never
  calls `setlocale`, so both engines match in the C locale whatever `LANG`
  says. That is deterministic and matches bash under `LC_ALL=C`; bash under a
  UTF-8 locale is Unicode-aware and we are not, because `setlocale` is
  process-global state and mutating it would be the same class of bug as a
  global signal disposition. MinRX with `LC_CTYPE` in the `C` locale takes its
  byte path, which is also its fastest.
- **`RegexError::Engine { code, message }`** carries the engine's own message,
  which is what bash prints after `invalid regular expression ...`; the meaning
  of `code` is the engine's (`REG_*` for the system engine, MinRX's codes
  otherwise). `RegexError::Unavailable` is the defensive result of asking for
  the system engine on Windows — the binary rejects the name before it gets
  there, with a usage error.
- **`Regex` is neither `Send` nor `Sync` nor `Clone`**: one thread, one pattern.
- **Measured by `crates/baash-bench`**, which calls this API and not a copy of
  it: `cargo bench -p baash-bench` prints the engine table, and `--shell <baash>`
  adds the in-shell loop and the rotating-pattern case. The numbers in
  `docs/performance.md` come from it, and `just bench` runs it.
- **`Cache` is a 16-slot LRU memo** keyed on (pattern bytes, case mode,
  engine). A miss compiles and inserts, evicting the least recently used
  pattern; a compile **error is not cached**; a clone starts empty; switching
  engines clears the memo. Sixteen slots cover the measured shapes — one
  pattern in a loop, two alternating, the patterns a completion function tests
  — and stay bounded: each entry is a pattern plus one compiled form. A
  hand-rolled array, not an LRU crate: the entries are kept in recency order
  and scanned newest-first, so the common case is one comparison, where a hash
  map would hash the whole pattern on every call. `Interp` owns one and `set_regex_engine` chooses the engine,
  so `=~` in a loop compiles once. It is not observable: no variable or output
  depends on a hit. Measured effect: `docs/performance.md`.

[minrx]: https://github.com/michaeljhaertel/minrx

### Completion built-ins and the `--rcfile` startup file

`compgen`, `complete` and `compopt` are wired: `impl CompletionSource for
Interp` answers the 24 `-A` actions from shell state, `ShellState::completions`
holds the `CompletionTable` (definition-ordered, like `AliasTable`), and
`ShellState::completion` is the run in progress, which is what makes `compopt`
valid inside a completion and an error outside it. `baash-runtime` gained the
workspace leaf `baash-pattern` for `-G`/`-X` matching.

At the prompt, the same registry also drives Tab: `crates/baash/src/complete.rs`
clones `ShellState::completions` into the engine before each prompt (see
`baash-complete`). The clone is the seam, so `complete -W` takes effect on the
line typed after the one that defined it — the rule must be in the prompt
snapshot, and the snapshot is taken before `read_line`. `-F` rules are carried
to `ShellCompleter`, which runs the function with the interpreter while the
editor holds the terminal; `-C`/`-G` rules still fall back to the default
completion (`docs/state.md` §4).

Sources that would be lies are stubs returning nothing rather than plausible
lists: `binding` (no line editor), `service`, `job`/`running`/`stopped` (no
job table), `disabled` built-ins (`enable -n` absent).

`compopt` has bash's other form too: `compopt [-o option] [+o option] [-DEI]
[name …]` edits the *saved* rule named by a command (or the default/empty/
initial rule), and reports `no completion specification` with status 1 when
there is none, instead of a usage error. A change to the rule of the command
currently being completed also reaches the run in progress
(`CompletionRun::set_command`), because the options a function reads back are
the ones the run started with; editing only the saved rule would apply one
keystroke late. bash-completion's `_comp_load` depends on this form, and so
does every `mpv` completion.

`crates/baash/src/inputrc.rs` reads exactly one readline variable:
`set completion-ignore-case on` from `$INPUTRC`, else `~/.inputrc`. bash's own
`compgen` honours it inside a completion, so with it set `compgen -f -- Me`
matches `MEGALOVANIA.webm` and `measure.py`; without it neither matches, and a
completion function whose `_filedir` finds nothing falls back to the whole
directory. It is applied in two places — `Interp`'s file action (which is what
`compgen -f` answers) and the engine's `keep_prefixed` — and nowhere else:
`complete`/`compgen` name matching stays case-sensitive, and the rest of
readline's inputrc is still not read.

One status code is deliberately not bash's, and annotated as a bug in the
suite: `complete NAME` with no action is 2 (bash 0). `complete -p` follows bash
otherwise. The `-o` options are printed in bash's table order (alphabetical)
rather than the order they were given, and once each, because the output is read
back and compared line for line. And `complete -p NAME` for a name with no spec
prints the names that do have one, reports each missing name as
`complete: NAME: no completion specification`, and exits 1 — the status is
load-bearing: bash-completion's loader asks `if compspec=$(complete -p --
"$cmd")` to find out whether a rule already exists, so answering 0 for a missing
rule makes every command look pre-completed.

The file action expands the *directory* part of the word and keeps the answer
as typed: `~/Doc⇥` gives `~/Documents` in the editor, and
`compgen -f -- '$HOME/Doc'` gives `$HOME/Documents`. That is bash's filename
path — its readline rewrite hook expands the word and puts the typed prefix back
after completion — and it lives in `Interp`'s file action, so `compgen -f`,
`-A file`/`directory` and the engine's file provider all go through it (the
editor routes a word that *begins* with `$NAME` to variable completion before
asking, which is `docs/state.md`'s known gap). Only tilde and parameter expansion
run: a word that spells `$(…)`, `` `…` ``, `$((…))` or `<(`/`>(` is left
exactly as written, so a completion never executes shell code (bash's filename
path leaves those literal too).

**`baash_runtime::vfs` is a mount table, not a file system.** A `Mount` is a
path prefix and a table of `(relative path, bytes)`; `Vfs` answers `file`,
`kind` and `entries` from it, matching bytes after a trailing slash and
requiring a component boundary (mounting `/a/b` never matches `/a/bc`). Only
`source`, the file predicates and pathname expansion ask, which is why the
mounted tree is invisible to `ls`, `cat` and any child process — with one
exception: `baash_utils::mounted_file` hands a *child that is this same
executable* the bytes of a mounted file by name, and the embedded `awk` asks for
bash-completion's helper (see the `baash-utils` section). There are no writes, no
symlinks and no `.`/`..` resolution inside a mount; `ShellState` clones the table
for a subshell, so paths and slices are copied and the bytes are not, and a
reader that takes a path with `..` in it resolves that itself.

**`baash_runtime::filecmp` answers `-nt`, `-ot` and `-ef` for both commands.**
`test`/`[` and `[[ … ]]` ask the same three questions about a pair of paths, and
bash answers them identically in both, so the predicates exist once —
`newer_than`, `older_than`, `same_file` — instead of twice and drifting. The
answers are bash's, which are not the obvious ones: `-nt` is "left is newer
than right, **or right does not exist**", a missing *left* is a false comparison
rather than a diagnostic, and `-ef` is device plus inode, so two names for one
file compare equal and a hard link is indistinguishable from its target. A
platform without inodes answers `-ef` false rather than guessing
(`docs/portability.md` §6). The mounted `Vfs` is not consulted: these are
questions about the real filesystem, as they are for `test`.

**`baash_runtime::filetest` is the one-operand half of the same rule**: `-O`
(owner), `-G` (group), `-N` (modified since it was last read), `-u`/`-g`/`-k`
(the set-id and sticky bits), the socket/character/block/FIFO tests, and `-t`
with `legal_number`. A question the platform cannot answer is false, never a
diagnostic: no uids means no owner to compare, so `-O` and `-G` are false on
Windows and so are the mode bits (`docs/portability.md` §6). A missing path
answers every one of them false, which is bash's answer and not an error.

`crates/baash` reads startup files only when the shell is interactive, and it
reads two layers. First **the shell's defaults**: `$XDG_CONFIG_DIRS/baash/config.sh`
when a distributor installed one, otherwise `config/config.sh` compiled into the
binary (coloured, hyperlinked `ls`, `ll`/`la`, coloured `grep`). Then **the
user's own**: `$XDG_CONFIG_HOME/baash/config.sh`
(`~/.config/baash/config.sh`), or `~/.bashrc` when there is none. Later layers
override earlier ones, which is what lets a user retune one alias without
copying the file, and what keeps the defaults improving with the shell.
`--rcfile FILE` replaces both layers and `--norc` disables both, and a missing
file is ignored at every step — which is what makes `--rcfile /dev/null` the
portable way to ask for no startup file at all. The bases come from
`baash_sys::dirs`, which applies the XDG rules: a relative `XDG_*` path is
ignored rather than resolved against the working directory, and the first
`$XDG_CONFIG_DIRS` entry with a `baash/config.sh` wins.

The startup path also decides which bash-completion library runs.
`crates/baash/src/bash_completion.rs` can compile one in (feature
`embedded-bash-completion`; the embed folder is `vendor/bash-completion/`,
which is not in git) and **mounts it in memory** at
`/__baash__/bash-completion`, naming
`/__baash__/bash-completion/bash_completion` as
`BAASH_EMBEDDED_BASH_COMPLETION` before the startup files run — so a machine
with no library installed still has one, and a single `baash.exe` is enough on
Windows. The mount is `baash_runtime::vfs::Vfs` in `ShellState`, and only three
layers consult it: `.`/`source` reads `Vfs::file`, `test`/`[`/`[[` answer
`-e`/`-f`/`-d`/`-s`/`-r`/`-x` from `Vfs::kind`, and pathname expansion lists
`Vfs::entries` — plus `bash_completion::mounted_file`, registered with
`baash_utils::set_file_source`, for the one child that has to read a file out of
the tree (`awk -f`, whose path bash-completion computes from `BASH_SOURCE`).
Nothing is written to disk, and no other external command can see the tree — it
is shell data, not a file system. An earlier design unpacked it
into the cache directory instead; on Windows that cost 475 ms of the first
start and a cache directory to version.

`config/config.sh` tries `BAASH_BASH_COMPLETION`, the two standard system
paths, and then the mounted copy, so a distribution's library wins over the one
in the binary. `flake.nix` copies `pkgs.bash-completion` into the embed folder
in `preBuild` (the dev shell does the same for `cargo test`) and records the
store path in `PROVENANCE`; a build without the folder is not an error — the
derive uses `allow_missing` and `bash_completion::install` answers `None` — so a
plain `cargo build` on a machine with no library is a shell without one.
Windows mounts the tree by default; elsewhere the feature is off, and
`--features embedded-bash-completion` is the self-contained build. `--norc`
skips the startup path and with it the mount.

### Arithmetic: who expands the text

`baash-vm/src/arith.rs` performs `$name`, `${name}` and `${name[expr]}` splicing
and double-quote removal itself, because `tree/words.rs` hands it the raw
arithmetic text. That makes it the **only** layer that may interpret escapes
inside an arithmetic expression: if the word layer ever expands first, the two
must not both do it, or `\$x`, single quotes, `${x:-w}`, `$(…)` and backticks
will double-expand.

`(( … ))`, `$(( … ))` and the three clauses of `for (( … ))` are the exception:
the evaluator re-reads each as one double-quoted word through
`Interp::expand_arithmetic` before arithmetic sees it, because bash expands
`${#a[@]}`, `$#` and `$(…)` there. The `for` condition and update are expanded
again on every evaluation, so a body that appends to the array extends the loop
(bash prints `8 6` for the same loop). Without that pass the header reaches the
parser with a literal `${…}`, which it reports as `arithmetic: expected a
name`.

The evaluator is total: every input either produces an `i64` (wrapping, like
bash) or an error with a message, never a panic and never a silently wrong
value. Short-circuiting is enforced by a `dead` flag: the untaken operand is
still *parsed* (so syntax errors surface) but reads, writes and division are
suppressed, which is what makes `0 && 1/0` and `1 ? 5 : x++` behave.

One measurement worth keeping: `**` binds *below* unary sign, so `-2**2` is
`4`, not `-4` — bash 5.3.20 and the suite agree, and the intuition is wrong.

### `[[ … =~ … ]]` and the right-hand side

Measured against bash 5.3.20, because the rule is not "quote removal" and not
"pass the bytes through":

- `a\.b` matches `a.b` and does **not** match `axb` — the backslash survives
  into the regex.
- a literal `\babc\b` does **not** match `x abc y` — the shell consumes the
  backslash, so the engine receives `b`.
- `r='\babc\b'; [[ $t =~ $r ]]` **does** match — a variable's backslashes
  reach the engine, where glibc treats `\b` as a word boundary.
- `"a.b"` matches only a literal dot, because every byte is quoted.

The one rule that explains all four: expand the word normally (which yields
bytes plus a per-byte quoting mask — [`Field`]), then **re-escape the
metacharacters that are quoted**. Quoted `.` becomes `\.`, quoted `b` stays
`b`. Unquoted bytes pass through untouched. This is why the matcher must take a
`Field`, not `&[u8]`.

`nocasematch` compiles with `new_icase`, not by folding the subject. An invalid
pattern reports bash's message and makes the `[[` command fail with status 2;
`BASH_REMATCH` is cleared on failure and otherwise holds one entry per capture
with non-participating groups as the empty string.

### Lexing and parse-time options

`lex_full` uses the default profile (`extglob` off); `lex_full_with(src,
extglob)` takes the parse-affecting option, and `parse_with` passes
`ParseOpts::extglob` through. This matters for exactly one decision: a
word-initial `!(…)` at the start of a statement is pipeline negation when the
option was off, and an extglob group when it was on. bash settles this at parse
time, so a chunk parsed with the option on must not invent the negation
reading. Every other extglob operator (`?(`, `*(`, `+(`, `@(`) is always a
group, because none of them can begin a command.

The lexer is a **superset** of bash's: with the option off, `echo @(a)` is the
word `@(a)` where bash reports a syntax error. A group that never closes is not
an error either — the `(` stays an ordinary word byte, which is how
`baash-pattern` degrades the same text.

### baash-spec

`--shell PATH` and every `--compare` reference are made absolute, but never
canonicalized: `/bin/sh` is a symlink to a multi-call binary on Alpine, and
`busybox`/`toybox` pick their applet from `argv[0]`, so resolving the link runs
the usage banner instead of a shell. Being absolute matters just as much: each
case runs in its own temporary directory, so a relative `--shell
target/debug/baash` would be looked up inside that directory and fail every
case. `std::path::absolute` is exactly that pair of properties.

`--locale NAME` sets `LC_ALL` for the shell under test **and** every reference,
so the comparison is like-for-like. `C` is the default because the suite's
primary expectations are byte-calibrated: measured, bash falls from 2574 to
2435 under `C.UTF-8`, while counting characters gains us 15. UTF-8 is therefore
a diagnostic mode, not the baseline.

**The helpers name their interpreter by absolute path.** `spec/oils/bin/*.py`
start with `#!/usr/bin/env python2`; when the harness substitutes its Python 3
equivalents it writes the shebang itself, from the `python3` it found on `PATH`.
`#!/usr/bin/env` assumes `/usr/bin/env` exists, which a minimal container and a
nix build sandbox both lack — the shims then exit 127 and every case that uses
`argv.py` fails for a reason that has nothing to do with the shell (357 cases,
measured). The same substitution runs whenever `python3` exists, even if
`python2` does too, so the vendored helpers' `env` shebang is never used.

### The binary's REPL loop (`crates/baash/src/main.rs`)

Before each `editor.read_line()` the loop, in order: swaps the history ring into
`ShellState`; runs
`PROMPT_COMMAND` (a scalar command or an indexed array, each element run in
turn) with its stdout captured through a seekable temporary file and re-emitted
above the prompt, appending a newline when the output did not end in one;
restores `$?`; syncs the `HIST*` knobs; renders `PS1` and `PS2` with
`Interp::render_prompt`; refreshes the completion engine from the shell
(`complete::refresh`: `PATH`, `PWD`, `HOME`, variable/function/alias names, the
history ring and the `complete` registry); swaps the ring back; and hands the
pair to `editor.set_prompt`. A `PROMPT_COMMAND` that calls `exit` leaves the shell. The
capture is why `PROMPT_COMMAND='echo -n x'` cannot corrupt the editor's column
model; a write straight to `/dev/tty` bypasses it. With `set -e` and a failing
`PROMPT_COMMAND`, bash exits and this shell does not (`docs/state.md` §4).

After `editor.read_line`, `read_command` strips the submit newline and, when
`interactive && histexpand && history`, expands the line against the ring
*without the current entry*. A changed line is echoed to stderr, the typed
entry is removed and the expanded one recorded (`:p` included; a failed event
is not recorded and leaves `$?` alone). `shopt -s histverify` sets the expanded
line with `Editor::set_initial_line` and reads again instead of running it; a piped
`-i` has no editing buffer, so `histverify` has no effect there (the line runs).
The editor's ring is swapped into the shell only for `run_named`, so the
`history`/`fc` built-ins see the same entries. A non-interactive pipe is still
one chunk; an interactive pipe now uses the line-at-a-time reader (bash
expands each line of `-i`, and the second line must see the first), while
`-i -c` stays whole-string and never expands.

### `--version` names the commit (`crates/baash/build.rs`)

`baash -V` prints `baash <package version> (<label>)`. The label is the commit
the binary was built from — `0cded50`, or `v0.2.0-12-g0cded50` once annotated
tags exist — with `-dirty` appended when the tree that compiled it had
uncommitted code. The package version is `0.0.0` for every build of this tree,
so the label is the only thing that tells two binaries apart, and it is what a
bug report quotes.

`build.rs` publishes it as the compile-time `BAASH_GIT_VERSION`, taking the
first source that applies: the environment variable of that name, which is
`flake.nix`'s `gitVersion` (`self.shortRev or self.dirtyShortRev or "unknown"`)
and the only one that can work in the Nix sandbox, where the store path built
from has no `.git`; `git describe --always --dirty --abbrev=7` in a checkout;
and `unknown`, for an unpacked tarball or a source drop with no history. A build
never fails over its label.

The flake passes it to the packages only — not to `cargoArtifacts` or the
Windows `deps` halves — because those are keyed on the workspace and shared
between commits: a per-commit variable there would rebuild the dependency graph
on every commit. (The portable builds set it too; they have no `cargoArtifacts`
to invalidate.)
`build.rs` registers `.git/HEAD`, the ref `HEAD` names, `.git/packed-refs`,
`Cargo.toml` and `crates/` with `rerun-if-changed`, because cargo reruns a build
script only for the paths it names and a commit moves the ref, not `HEAD`; a
watch on `HEAD` alone would leave the previous commit's label in the binary. A
change outside those paths (a document, the flake) does not relabel, so a label
without `-dirty` means "no code was edited", not "the tree is clean". The test
is `crates/baash/tests/version.rs`.

### baash-vm additions

`Interp::each_candidate` is the single resolution walk (alias → keyword →
special → function → intrinsic → regular/extension → `PATH`); `resolve()` is
gone. The `PATH`/hash table lives on `Interp`. `hash` and `mapfile`/`readarray`
are executor bodies with registry stubs, like `read` and `cd`, because their
state is the hash table and the descriptor table. `read::read_record` is the
record reader `mapfile` shares with `read`.

`Interp::function_names()` lists the function table for the completion bridge
(the other completion-relevant state is already reachable through
`ShellHost::state`). It returns names only, sorted and deduplicated.

`Interp::repl_prompt_context()` and `Interp::render_prompt(template)` are the
prompt seam the binary uses before every line. The context is
`Shell::prompt_context()` with `\!` set to the ring's *next* number (the line
has not been recorded yet) and `\l`/width read from the terminal on stdin;
`render_prompt` runs the shared expander with the shell as its second-pass host
and puts `$?` back afterwards (a prompt `$(false)` must not change the status
the next command sees). `Interp::restore_status(status)` is the same
save/restore for `PROMPT_COMMAND`, which runs between commands.

`Interp::pattern_flags()` answers from `shopt`: `extglob` and `nocasematch` are
the pattern dialect, while `utf8` stays off (byte units, C locale — the policy
`${#x}` counts with). `shopt` itself is a state-only runtime built-in over the
option table, so an unknown name is an error rather than a silent no-op.


---

## Diagnostic codes

Each crate owns a hundred-range, so a code identifies the layer that produced
it and never has to be looked up to be disambiguated. Codes are stable; message
text is not — anything matching on stderr should match the code.

| range | owner | examples |
|---|---|---|
| 1xx | `baash-syntax` | 1 unterminated, 2 need more input, 3 unexpected token |
| 2xx | `baash-vm` (reserved) | the POSIX §2.8.1 consequence layer |
| 3xx | `baash-lang` | 301 unsupported operator, 302 parameter null, 303 unset |
| 4xx | reserved | redirection and I/O |
| 5xx | `baash-runtime` | 508 builtin not implemented yet, other state errors |

`baash-diag` produces no codes of its own; it renders them.

---

## Pending

Wave 2 (execution) and wave 3 (the editor) have not landed yet.
