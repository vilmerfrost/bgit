# bgit 2.8.0

Pure Blood `0.0.30` Git repository library and CLI, built with `bsafe` and `btelemetry 0.4.0` (CLI only; the library declares `caps: [.Fs, .Scheduler]`).

- **Read & write parity:** In-process `init`, `status`, `add`, `commit` (including native `MERGE_HEAD` completion and `--expected-head`/`--expected-tree` verification), `log`, `show`, `diff`, `blame`, `refs`, `rev-parse`, `merge-base`, `merge-tree`, `config`, `remote`, `ls-files`, `for-each-ref`, `symbolic-ref`, `branch`, and `worktree list --json`.
- **Agent-focused workflows:** Paginated `diff --hunk-index` / `--by-symbol` with staleness-checked cursors, deep `log` (`-S`, `--grep`, `-L`, `--symbols`), `lane-diff`, in-memory `trial-merge`, fenced `show <rev>:<path> -o <file>`, and guarded local rewrites (`amend`, `reset --soft`, `stash`, `branch --prune-merged`).
- **Fail-closed hardening:** `BGIT_LOCK_FENCE=1` disables `--no-fence` before dispatch, `include.path` / `includeIf` in repository config fails closed (`Unsupported`, exit 4), `core.abbrev` validates eagerly with exit 128, and shallow merge commits suppress grafted parents across `for-each-ref`, `show`, and `log`.

See [README.md](README.md) for commands, library API, limits, and exit codes.
The release gate is `0` lint findings (`blood lint` in root and `cli/`), `139` unit tests (`blood test`), `35/35` torture checks (`bgit torture-check --all`), and `0` hazards (`bsynth scan --repo . --json`).
