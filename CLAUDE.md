# CLAUDE.md: `bgit` v2.8.0

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide list` and `blood show <symbol>` before you
   write Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, the library has `caps: [.Fs, .Scheduler]` and starts nothing, `provide { std.sys.Host }` stands in
   `cli/main.blood` and `test` blocks only, functions of 450 lines or less, fail closed.
3. Gate: `blood check && blood lint && blood test` (`141` tests), `blood build --release -o ./bgit`, `./bgit torture-check --all` (`36/36`), then
   `bsynth scan --repo . --json` (0 hazards).
4. Stock Git is the judge of every answer and of every byte that `init`, `add`, `commit` and the local rewrites write. A difference is a bug or a line in the
   README under "Where it differs from Git".
5. The public API in [README.md](README.md) and the help in `cli/args.blood` change with the code, in the same commit.
6. bgit runs no hook, no filter and no `git`, makes up no author, and gets no push. `--help` and each commit say that hooks were
   skipped. Worktrees are made with `bsap`.
7. `bgit commit` finishes `MERGE_HEAD` merges natively since `2.5.1`, in repositories and linked worktrees: after `git merge` stopped,
   `bgit add` the resolution, then `bgit commit -m <message>` or `-F <file>` (or `--no-edit` for the message of `git merge`). No stock
   `git commit` is needed. Check 25 of the torture run compares this with Git.
8. `bgit init` and `bgit rev-parse` (since `2.5.2`) answer as stock Git does. `rev-parse` uses Git's exit codes (128, and 1 for
   `--verify --quiet`); exit code 2 with nothing on standard output means that the caller has to ask Git. `init` never writes over
   what is there. Check 27 compares both with Git.
9. `main` records each call with `btelemetry`. Pass it only the names that `label` gives, and keep it out of the library and of `--help`.
10. `log -N`, `-n N` and both `--limit` forms share a count. Keep `--oneline`, short status flags,
    `diff --numstat`, `diff --name-only` and command hints in check 24. Compact text keeps the original JSON fields.
11. Keep seed 253 round 16 and skewed dates in check 11. Check 10 covers kana and Hangul. Compare upstream and tree ids,
    prefix, cdup, Git directory detection, absolute paths and worktree-specific `--git-path` output with Git in check 27.
12. `config`, `remote`, `ls-files`, `for-each-ref`, `symbolic-ref`, `blame`, `status -z` and `merge-base --is-ancestor` (since `2.6.0`) only read
    and print Git's bytes. What bgit cannot answer as Git does ends with exit code 2 or 4 and nothing on standard output. Checks 28 to
    33 compare them with Git. `Repo.look_ahead` (threads) and the check of packs once per question must not change an answer.
13. In 2.7.0 check 34 covers review, discovery, URL and history commands. Preserve all earlier JSON fields. Keep `diff --stat` graphical and compare `--check` diagnostics and exits with Git.
14. Hash the staged tree without writing it. Check `--expected-head` and `--expected-tree` under the index lock. Keep the final ref check, amend author preservation, trailers and skipped-hook fields.
15. Keep `-C` stackable, quoted environment overrides in the CLI and worktree discovery read-only. Recovery suggestions must lead to supported help or a working command.
16. `amend`, `reset --soft`, `stash` and `branch --prune-merged` (since `2.8.0`) are local only. Keep their guards, `--dry-run`, the old id and `restore`. They never touch
    `refs/remotes`, a protected branch is never deleted, and `stash` refuses what it cannot put back byte for byte. Check 35 compares them with Git.
17. `ls-files`, `for-each-ref`, joined short flags, bare paths in `diff`, `log -S`, `--grep` and `-L` print Git's bytes (check 35). `--hunk-index`, `--by-symbol`, `--symbols`,
    `lane-diff` and `trial-merge` are bgit's own. A stale cursor ends with exit code 2.
18. An expected "no" (exit code 1) goes to telemetry as `ExpectedMiss`, never as an error.
