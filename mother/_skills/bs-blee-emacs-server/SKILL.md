---
name: bs-blee-emacs-server
description: Use when Claude needs the user's running Blee/Emacs --- to read its state (a variable, whether a hook or a reloaded function is in place, *Messages*), to check a Blee/magit setting, or to regenerate dblocks that only Blee can expand --- Blee panel dblocks (`blee:bxPanel:foldingSection` headings after a `:title`/`:anchor` change, navigation, top controls, `blee:panel:*` buttons) and COMEEGA ones (`b:py3:cs:cmnd/classHead`, `b:py3:cs:framework/csuListImportPlus`, `setup.py`'s `b:py3:pypi:setup/*`) --- one dblock through `emacsclient`, or whole files with `/bisos/blee/bin/bx-dblock -p emacsSocket=<socket>`; Claude does this itself rather than leaving it to the user. Also when `emacsclient` says "can't find socket", or `bx-dblock` reports success but changes nothing. Covers getting the socket path (the user, the prompt's `emacs=`, the partner file), `emacsclient -s`, read-only versus state-changing use, running `bx-dblock -p emacsSocket=` and reading its result, and the pitfalls (Blee's debugger holding every client in `*Backtrace*`, the global dblock regexp, stale sockets, several Emacs instances, reload without `config|main`), and authoring new Blee elisp as COMEEGA `b:elisp:defs/*` dblocks. Also when a Blee is slow (diagnosing it read-only: GC counts, `menu-bar-update-hook`, timing hook functions, gcmh) or when elisp must be tried interactively without touching the user's Blee (a fresh Blee started for the test).
---

# Using the User's Running Blee (emacsclient)

Claude can reach the user's running Blee through its server socket with `emacsclient`. That gives
two things: *reading* Emacs state instead of asking the user to type `M-:` checks, and
*regenerating dblocks* that the pure-Python `py-dblock.cs` cannot expand (see `dblock-authoring`).
It is the user's live editor: read freely, change only with agreement.

## 1. Get the socket path --- ask the user

Most reliable: ask the user to evaluate, in the Emacs they mean (`M-:`),

```elisp
(expand-file-name server-name server-socket-dir)
```

and give you the result, e.g. `/tmp/emacs1000/blee-3.1-31.1-1522377`. Blee names its server
`blee-<bleeVer>-<emacsVer>-<pid>`. In a privileged container `/run/user/<uid>` may not work and
the sockets are under `/tmp/emacs<uid>/`. If `(server-running-p)` is nil there, the user starts it
with `M-x server-start`.

Two other sources, when they apply:
- *The prompt names it*: a prompt sent from Blee (blee/vscode-claude) may carry
  `emacs=<socket>`, as `/bx-session-start emacs=… register=…` does. Use that one.
- *The partner file*, when the user asks Claude to use Blee: `vscode.cs -i vscodePartner` prints
  the live partner Emacs (socket, pid) that `b:vscode/init` recorded in
  `/bisos/var/blee/vscode/partner-<user>.json`, or why there is none. Do not go looking for an Emacs
  unasked: an AI-Activity in pure VS Code has none, and that is normal.

Guessing from `ls /tmp/emacs<uid>/ /run/user/<uid>/emacs/` is a fallback only: there may be several
live Emacs instances (not all with the latest reloads) and dead sockets left by exited ones (an
`emacsclient` to one may hang, or print `Terminated` under `timeout`).

## 2. Read state

Always with a timeout (a dead socket hangs) and small printed values:

```bash
S=/tmp/emacs1000/blee-3.1-31.1-1522377
timeout 10 emacsclient -s $S --eval '(emacs-pid)'
timeout 10 emacsclient -s $S --eval "(memq 'some-fn some-hook)"
timeout 10 emacsclient -s $S --eval '(with-current-buffer "*Messages*"
  (buffer-substring-no-properties (max (point-min) (- (point-max) 2000)) (point-max)))'
```

Where a function came from: `(find-lisp-object-file-name 'fn 'defun)`. Truncate `prin1-to-string`
of function bodies. Reading is fine without asking.

## 3. Change state --- only when asked

Evaluating something that changes the user's Emacs (re-running `(bcpg:<pkg>:config|main)` after a
file reload, toggling a mode, visiting files) needs the user's agreement. Never save or kill the
user's buffers, and never leave a mode changed: restore what you changed (and say so).

Some commands carry that agreement in their invocation: `/bx-git-commit-walk` opens each repo
with the user's `gitOpener` (`aiActivity.cs` userConfig; for Blee, `vscode.cs -i bleeMagit`: its
magit status, frame raised), and `/bx-session-start register=<function>` calls the function the
prompt names. They do that and nothing more. A lower layer never names Blee's functions: the
prompt or a setting supplies them.

## 4. Regenerate dblocks

The user's keys (global `F7 d` map) and the functions behind them --- Claude calls the same
functions through emacsclient:

| Keys     | Function                          | Does                                                    |
|----------|-----------------------------------|---------------------------------------------------------|
| `F7 d d` | `org-dblock-update-re-major-mode` | set the dblock regexp from the major mode, update the one dblock at point |
| `F7 d b` | `org-dblock-update-buffer-bx`     | re-run the major mode, update *all* dblocks in the buffer |
| `F7 d u` | `org-dblock-bx-blank-this`        | blank one dblock                                        |
| `F7 d c` | `org-dblock-bx-blank-buffer`      | blank all                                               |

They work in every COMEEGA mode (elisp, bash, python, latex). `F7 d d` always works because it
sets the regexp first. `org-dblock-start-re` / `-end-re` are *globals*, left by whichever mode hook
ran last, so `F7 d b` and an `emacsclient` update can use another buffer's regexp. So Claude always
sets the regexp from the target file's mode first --- `(org-dblock-mode-comment-regexp-bx)` in that
buffer --- then updates. That function (loaded from env3 `legacy/bx-dblock-lib.el`, not
`poly-dblock.el`) maps the mode to the marker: `;;;#+BEGIN:` elisp, `%%%#+BEGIN:` LaTeX,
`####+BEGIN:` org-mode, shell, HTML and the default, but `#+BEGIN:` at column 0 in
`org-msg-edit-mode` (`.orgMsg` mailings). "Not at a dynamic block" means the regexp is not this
buffer's: set it and retry. Never rewrite a file's markers to fit the current regexp. It also comes
when the search for the dblock lands on a line that only names it (`setup.py` has a
`# b:py3:pypi:setup/<name>` comment above each): anchor the search on `BEGIN: <dblock>`.

Regenerating acts in the user's Emacs and writes the file. A session started with `emacs=<socket>`
and asked to work on panels or dblocks has the user's agreement for the files it changed: regenerate
them yourself, do not leave it to the user. Otherwise ask first.

Find the buffer with `find-buffer-visiting`, not `get-file-buffer`: a panel opened through a
`panel-goto` link is visited as `//bisos/panels/...`, and `get-file-buffer` on the repo path misses it
(found 2026-12-24). Read-only first: `(buffer-modified-p b)` (unsaved work: stop and ask) and
`(verify-visited-file-modtime b)` (nil: the buffer is behind Claude's edits on disk; revert it).

*The file is open in the user's Emacs* (not modified): work in that buffer and save it; do not kill it.

```bash
timeout 90 emacsclient -s $S --eval "(with-current-buffer (find-buffer-visiting \"<file>\")
  (revert-buffer t t t)                 ; pick up Claude's edits on disk (only if unmodified!)
  (org-dblock-mode-comment-regexp-bx)   ; as F7 d d does
  (list (condition-case e (progn (org-dblock-update-buffer-bx) 'ok) (error (list 'ERR e)))
        (progn (when (buffer-modified-p) (save-buffer)) (buffer-modified-p))))"
git -C <repo> diff -- <file>
```

If the buffer is *modified*, stop and ask: the user has unsaved work there.

*One dblock* (the equivalent of `F7 d d`) --- prefer it when only one block changed (a panel section
whose `:title` or `:anchor` you edited): the whole-buffer update above, and `bx-dblock`, also refresh
every other block to the current templates (navigation lines, top controls, footers, "This File").
Match the block by its header:

```bash
timeout 60 emacsclient -s $S --eval "(let ((debug-on-error nil) (debug-on-signal nil)
       (b (find-buffer-visiting \"<file>\")))
  (with-current-buffer b
    (if (buffer-modified-p) 'REFUSED-modified
      (unless (verify-visited-file-modtime b) (revert-buffer t t t))
      (save-excursion
        (goto-char (point-min))
        (if (not (re-search-forward \"^####\\\\+BEGIN: blee:bxPanel:foldingSection .*:anchor \\\"<anchor>\\\"\" nil t))
            'NO-SUCH-DBLOCK
          (beginning-of-line)
          (org-dblock-mode-comment-regexp-bx)
          (list (condition-case e (progn (org-dblock-update) 'ok) (error (list 'ERR e)))
                (progn (when (buffer-modified-p) (save-buffer)) (buffer-modified-p))))))))"
git -C <repo> diff -- <file>
```

`(ok nil)` is updated and saved. Other dblock signatures: change the regexp's signature and key (e.g.
`^####\\+BEGIN: blee:bxPanel:terseTreeNavigator` for a panel's Decedents/Siblings/Ancestors lines).

*A file not open in the user's Blee*: open it there by the path its links use (a panel's
`/bisos/panels/...` form, as its "This File" line shows), update the one block as above, and kill the
buffer again --- only if you opened it (`(find-buffer-visiting f)` was nil before). Or use `bx-dblock`
(whole file, below), or a fresh Blee. A repo file is opened by `/bisos/git/bxRepos/...`, never
`/bisos/git/auth/...`: the particulars dblock's "This File:" line takes the path it was opened by.

Verified 2026-12-24 in the user's Blee: on a panel section already current (byte-identical result), and
on a panel not open there whose `terseTreeNavigator` named sub-panels that had become symlinks (opened,
that block alone regenerated, saved, buffer killed; the diff was that block only).

*Any file, open or not --- the usual way:* `bx-dblock` with the socket named (since 2026-11-01;
blee/vscode-claude WorkPlan 6.2). Without `-p emacsSocket=` it looks for the Emacs *around* the
shell, which Claude's shell is not inside: it fails, or silently uses another Emacs.

```bash
bx-dblock -p emacsSocket=$S -i dblockUpdateFiles /bxRepos/<repo>/<file> ...   # path or socket name
git -C <repo> diff -- <file>
```

It calls `org-dblock-update-file-bx` (env3 `legacy/bx-dblock-lib.el`), which prints one result per
file:
- `"updated: <file>"`; `"updated, N dblock errors (see *Messages*): <file>"` when org logged a
  failing dblock and went on;
- `"refused: buffer X has unsaved edits"` or `"... is out of date with its file"` --- stop and tell
  the user;
- `"error: <file>: <message>"` --- nothing was saved; a buffer it opened is dropped.

A buffer the user already had open is updated in place and left open; one it opened is closed.
Called from outside Emacs it binds `debug-on-error` and `debug-on-signal` to nil (see Pitfalls).
For bash files it falls back from the old file-local `major-mode: shellscript-mode` to `sh-mode`.

- *Pass the path to write*: the "This File" lines show the path given, so give the form the file's
  "This File" line already shows (=/bxRepos/...=, or =/de/sys/lcnt/...= for an LCNT document), not
  the true path (verified 2026-11-30: the =/de/sys/lcnt= path left an LCNT body unchanged).
- *All* dblocks of the file are updated, not only yours: stale file-level blocks (proclamations,
  authors, top controls, folding sections, package-adoption defuns) are refreshed to the current
  templates, and a =.cs= gets a new =csInfo['version']= stamp. Review the whole diff, say so, and
  restore a stamp-only change if the user did not ask for it.
- Test first in a fresh Blee (section 6) when the file or the dblock is new to you.

Verified 2026-11-01: in fresh Blees, on bash (`figProc.sh`), org (an AI-WorkPlan) and Python
(`vscodeClaude.cs`), refusals, an error, an open buffer; in the user's Blee on an AI-WorkPlan and an
elisp file, both open there.

## 5. Authoring Blee elisp the COMEEGA way

New definitions in Blee elisp are dblock headers, not plain `defun`s (see `comeega-authorship`).
Write the header and the part after `;;;#+END:` (arguments, the `" #+begin_org ** DocStr: ..."`
docstring, the body); regenerate to get the org heading and the `(cl-defun name (` line:

```elisp
;;;#+BEGIN:  b:elisp:defs/cl-defun :defName "pkg:area/verb" :advice ()
;;;#+END:
                     )
   " #+begin_org
** DocStr: One line on what it does.
#+end_org "
  ...body...)
```

`b:elisp:defs/cl-defun` (the user's preference) or `b:elisp:defs/defun`; group related definitions
under `;;;#+BEGIN: blee:bxPanel:foldingSection :outLevel 1 :title "..." :extraInfo "..."`.
`b:elisp:defs/defvar` exists but nothing uses it yet; a plain `defvar` inside the section is fine.
A `bcpg:` package's `setq` / `add-hook` forms go in its `bcpg:<pkg>:config|main`.

## 6. Test in a fresh Blee, not the user's

To try elisp interactively (a new command, a hook, a partner file), start a Blee of your own and
drive it only through its socket. The user's Blee stays untouched.

```bash
ls /tmp/emacs$(id -u)/ > /tmp/sockets.before                  # (use the scratchpad)
(blee -p emacs=31 -i run > /tmp/blee-run.log 2>&1 &)           # a new frame on DISPLAY
for i in $(seq 1 60); do n=$(ls /tmp/emacs$(id -u)/ | grep -v -x -f /tmp/sockets.before); \
  [ -n "$n" ] && break; sleep 2; done; S=/tmp/emacs$(id -u)/$n  # its socket, about 15 s
sleep 20                                                       # let init finish
timeout 20 emacsclient -s $S --eval '(featurep (quote b:vscode:claude))'
...                                                            # the test
timeout 10 emacsclient -s $S --eval '(run-at-time 0.2 nil (function kill-emacs))'
```

- In dev mode (`b:g:dev:mode?`) straight builds a blee-pkg from its local repo, and the build
  directory links to the repo's files: the fresh Blee loads the code as it is on disk. A *new* file
  may need a straight rebuild.
- `kill-emacs` through a timer lets `emacsclient` return first; `kill-emacs-hook` runs (check what
  it should clean up, e.g. a partner file).
- A fresh Blee may take over something the user's holds (a partner role, a port): avoid running
  such setup at startup, or undo it.
- Anything that acts on another program (VS Code, the clipboard, X focus) still needs the user
  watching.
- A fresh Blee loads env3 and the blee-pkgs from disk: a changed =bx-dblock-lib.el= is live in it
  without a =load-file=; the user's Blee needs the user's =load-file=.
- *If it stops answering* (every `emacsclient` times out), look at it:
  `env DISPLAY=:1.0 import -window <id> shot.png` (`xdotool search --pid <pid>` for the id) and read
  the image. A `*Backtrace*` frame means its debugger holds it; keys sent with `xdotool` may not
  reach it under VNC. It is yours: `kill <pid>`, fix the cause, start another.

## 7. Diagnose a slow Blee, read-only

Compare a slow instance with a fast one (or the same one before and after), changing nothing:

```bash
timeout 15 emacsclient -s $S --eval '(list :uptime (emacs-uptime) :gcs gcs-done :gcElapsed gc-elapsed
  :buffers (length (buffer-list)) :timers (length timer-list) :idleTimers (length timer-idle-list)
  :mbuh (mapcar (lambda (f) (if (symbolp f) f (quote <lambda>))) menu-bar-update-hook)
  :pch post-command-hook)'
timeout 60 emacsclient -s $S --eval '(progn (require (quote benchmark))
  (benchmark-run 5 (some-hook-function)))'   ; (seconds GCs gc-seconds) for 5 runs
```

- *Per-redisplay hooks* (`menu-bar-update-hook`, `post-command-hook`, `pre-command-hook`) are the
  usual suspects: time each function with `benchmark-run`. Found 2026-10-31: the Acts and Apps
  menus rebuilt themselves from `menu-bar-update-hook`, 1.26 s and 0.26 s per run (fixed in
  `env3/legacy/modes-menu.el`, `apps-menu.el`).
- *A fast instance may be fast by accident*: when a function in such a hook signals an error,
  Emacs removes it from the hook. Compare the hook lists; a function present in the slow one only,
  and menus half-built in the fast one, point there.
- *gcmh* (Doom's GC handler) shows `gc-cons-threshold` at `gcmh-low-cons-threshold` (800000)
  whenever the user is idle, which is when an `emacsclient` query runs; while commands run it is
  `gcmh-high-cons-threshold` (64 MB). Doom's `early-init.el` disables GC during startup and relies
  on gcmh to reset it. A low threshold in a query is not a bug. GC counts follow idleness too
  (gcmh collects at each idle): compare them as a hint, time the functions as the evidence.
- `Error muted by safe_call … keymap-canonicalize` in `*Messages*` comes from menu items whose label
  is an expression (a Blee idiom): noise, not slowness.
- To relieve a slow instance, a `remove-hook` of the culprit is reversible --- with the user's
  agreement, as for any change. The profiler (`M-x profiler-start`, `cpu`, then
  `profiler-report`) is the user's to run.

## Pitfalls

- *Blee's debugger holds every client.* Blee runs with `debug-on-error` set to t: an error inside an
  `--eval` opens `*Backtrace*`, a recursive edit, and that `emacsclient` and every later one wait
  until someone presses `q` in that Emacs. Wrap anything that may fail:
  `(let ((debug-on-error nil) (debug-on-signal nil)) (condition-case e ... (error (list 'ERR e))))`.
  Org's `org-map-dblocks` then only logs a failing dblock ("Error during update of dynamic block").
- *Elisp that a dblock runs must not visit files.* `find-file` runs the visited file's major-mode hook,
  which resets the global `org-dblock-start-re` / `-end-re` in the middle of the update; symptom:
  "Dynamic block not terminated" in a LaTeX or org buffer after a dblock read an `.el`. Read with
  `(with-temp-buffer (insert-file-contents f) ...)`. Found 2026-12-18 (env3 `b:file:read/asSexp`).
- *Org masks arity errors in elisp links.* `org-link-open` catches `wrong-number-of-arguments` from a
  link's follow function and retries with one argument, so any arity error inside an `[[elisp:...]]`
  form shows as `(wrong-number-of-arguments org-link--open-elisp 1)`. Evaluate the link's form
  directly (`--eval` or `M-:`) to see the real one. Found 2026-12-19 (an `unintern` in MTDT).
- *A minibuffer open in the user's Blee* shows as `(recursion-depth)` 1: the user's own prompt; it
  does not block `emacsclient`. Do not answer it.
- *Before an Edit or Write of a file the user may have open in Blee* (a WorkPlan, a DevStatus), not
  only before a dblock update, check it read-only:
  `(let ((b (find-buffer-visiting "<file>"))) (and b (list (buffer-modified-p b) (verify-visited-file-modtime b))))`.
  `nil`: not open. Modified (`t` or `autosaved`): stop and ask the user to save --- writing on disk
  loses one side. Unmodified but `verify-visited-file-modtime` nil: the buffer is behind the file
  (an earlier write); fine to write, and tell the user to revert it before editing there. An org
  archive done in Blee is the usual cause of a modified WorkPlan: org saves the archive file at
  once and leaves the WorkPlan buffer unsaved.

- *Feature names are not file names.* `poly-dblock.el` provides the feature `comeega`, so
  `(require 'poly-dblock)` fails with file-missing; check `(featurep 'comeega)` instead.
- *A file reload does not re-run `bcpg:<pkg>:config|main`*: the `setq` / `add-hook` forms of a Blee
  package adoption live there. After the user reloads such a file, they (or you, when asked) run
  `(bcpg:<pkg>:config|main)` once; `add-hook` does not duplicate.
- *Several Emacs instances:* check which one has the setup (`(emacs-pid)`, a variable you expect).
- *Dead sockets:* `timeout` every call; a socket that does not answer in 5--10 s is stale.
- *Magit's commit buffer* is marked unmodified after `git-commit-setup-hook`; text inserted by a hook
  is not saved unless the buffer is marked modified before finishing (see
  `b:vscode:claude:magit:commitMsg/offer` in blee/vscode-claude's `b:vscode:claude.el`).

## References

- `/bisos/blee/bin/bx-dblock` (`-p emacsSocket=`), `/bisos/blee/bin/bleeLib.sh`
  (`vis_thisEmacsClient`, `vis_emacsServerSocketFromEnv`, `vis_emacsClientMatching`).
- `/bisos/blee/env3/legacy/bx-dblock-lib.el` (`org-dblock-update-file-bx`,
  `org-dblock-update-buffer-bx`, `org-dblock-mode-comment-regexp-bx`);
  `/bisos/git/bxRepos/blee/poly-dblock/poly-dblock.el` (the mode hooks).
- Skill `dblock-authoring` (which dblocks need Blee); skill `blee-pkg-authorship` (testing a blee-pkg).
