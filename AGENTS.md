# AGENTS.md: `bgit` v2.8.0

## Rule #1: run `blood guide` first

Before you write or edit Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## What this repository is

Two packages in one workspace:

- `src/` is the library `bgit`. It has `caps: [.Fs, .Scheduler]`, starts nothing and provides nothing outside `test` blocks. Only `bgit.init`,
  `Repo.add`, `Repo.commit`, `Repo.save` and the local rewrites (`Repo.amend`, `reset_soft`, `prune_merged`, `stash_push`, `stash_apply`, `stash_drop`) write.
- `cli/` is the program `bgit.cli`. `cli/main.blood` has the only `provide`: the host, `std.os.Libc` for the owner of a file and the
  telemetry log, threads (`std.tasks.PoolTasks`) for the syncs (`HostSystem`, a layer of `bgit.System`) and for `Repo.look_ahead`, and `btelemetry.TelemetrySys`.
  `cli/torture.blood`, `cli/torture_write.blood`, `cli/torture_merge.blood`, `cli/torture_telemetry.blood`,
  `cli/torture_plumbing.blood`, `cli/torture_queries.blood`, `cli/torture_review.blood`, `cli/torture_v280.blood`, `cli/torture_diff.blood` and `cli/lab.blood` are the only files that start other programs.

The public API and every difference from Git stand in [README.md](README.md). Change them together with the code.

- Blood only: 0% Python. No other language, wrapper or test script. The shell lines in the torture files make fixtures.
- Functions stay at 450 lines or less.
- No personal paths, private hosts or private repository names in code, docs and tests.

## Where things are

| Files | What |
|---|---|
| `api`, `api_write`, `render`, `json`, `bridge`, `error` | the public side; `api_write` has `add` and `commit` |
| `api_init`, `api_parse` | making a repository; what `rev-parse` asks: where a folder lies, which object a revision names, short ids |
| `api_query`, `listing`, `blame`, `rename`, `mailmap` | refs, symbolic refs and ancestry for scripts; `ls-files`; who wrote a line, with Git's search for a renamed file |
| `api_deep`, `ranges` | `log -S`, `--grep`, `--symbols` and `-L`; how a range of lines moves through a diff |
| `api_hunks` | the hunk index with symbols, lanes and trial merges |
| `api_rewrite`, `api_stash`, `api_save` | amend, soft reset and pruned branches; the stash; `show -o` |
| `repo`, `disk`, `config` | finding the repository; reading its files without following links |
| `odb`, `midx`, `cgraph` | objects, packs, multi-pack-index, commit-graph |
| `refs`, `graph`, `commit`, `tree` | refs, history, merge bases, revisions |
| `index`, `work`, `seek`, `ignore`, `wild`, `attr`, `nfc`, `spec` | the index and the checkout; `seek` looks at one path for `add` |
| `delta`, `xdiff`, `patch` | which files differ, which lines, and the text of it |
| `merge3`, `merge_tree` | merging lines and trees in memory |
| `write`, `stage`, `record`, `ident` | locks, loose objects and logs; the next index file; trees and commits; who and when |
| `unfinished` | the merge that `git merge` left open: `MERGE_HEAD`, `MERGE_MODE`, `MERGE_MSG`, and their end |
| `cli/args`, `cli/message`, `cli/main`, `cli/plumbing` | flags, help and the names for telemetry; the message of `-m` and `-F`; the commands; `init` and `rev-parse` |
| `cli/settings`, `cli/queries` | `config` and the search for the system's file; `symbolic-ref`, `remote` and `blame` |
| `cli/listing`, `cli/refs` | `ls-files`; `for-each-ref` with its formats and sort keys |
| `cli/deep`, `cli/hunks`, `cli/rewrite` | deep `log`; hunk pages, `lane-diff`, `trial-merge` and `show -o`; the local rewrites |

## Rules for changes

- **Stock Git is the judge.** A new answer gets a comparison in `cli/torture.blood`. What writes gets a case in
  `cli/torture_write.blood`, a merge one in `cli/torture_merge.blood`, `init` and `rev-parse` in `cli/torture_plumbing.blood`, the other questions of scripts in `cli/torture_queries.blood`: Git and bgit do the same work in twin repositories, and the
  ids have to be the same, and so have the names of the files in the Git folder. Compare with Git's global configuration masked.
  Require a successful `git fsck --full --strict` on both sides of each write comparison.
- **Fail closed.** What bgit cannot read as Git would is a typed error, never a guess. Damage is `Corrupt`, a way out of the
  repository is `Refused`, a feature that is missing is `Unsupported`.
- Every file of the Git folder is opened through `bgit.disk`, and every file of the checkout through `bsafe.pinned`. One exception:
  a name with a backslash, which `bsafe` does not open, is read by `bgit.disk.checkout_read` after the fence has judged the name.
- Whatever gives file content away or stages it asks `barred` first.
- Both CLI entry paths use `parse_cli`. With `BGIT_LOCK_FENCE=1`, refuse the `--no-fence` flag before dispatch (exit 3).
- **A write is all or nothing.** Take the lock, ask everything that could refuse, write every file under another name, `settle`
  (sync all, then rename the objects), `land` the lock last. A failure calls `abandon` and `drop`. A lock that exists is an error:
  never wait for it and never remove it. Verify changed blobs before building a commit. Lock the worktree's HEAD as well as
  the shared branch when committing on a branch.
- **bgit runs no hook and no filter, and cannot push.** `commit --help` and each commit say which hooks were skipped. The author comes
  from Git's configuration; bgit never makes one up. Do not add a way to push or to move a ref by force.
- **Local rewrites are guarded, and can be undone (since 2.8.0).** `amend` refuses protected branches and commits that a remote has, unless
  `--allow-local-rewrite` is there. `prune_merged` deletes only what the base reaches, and never a protected branch, the base or a branch in use. No rewrite touches
  `refs/remotes`. Each has `--dry-run`, and its answer holds the old id and a `restore` command. `stash` writes its commit and its log before the first
  file, merges in memory before `apply`, and never leaves conflict markers. What Git would convert on the way to the disk is `Unsupported`.
- Check 36 compares dirty submodule patches, nested status and staged exact renames with Git. Match only after path filtering.
  Propagate nested tracked and untracked changes separately. Keep the JSON state for a missing indexed submodule.
  For each destination, prefer a matching basename among the first 100 unused compatible sources, then fall back to the first.
  In rename stats, a shared directory and filename can leave one side of the braces empty.
  Keep `--no-renames` and the library defaults. A dirty suffix alone changes the patch but counts as 0/0.
  Preserve porcelain status. Short status uses M, m and ? while JSON keeps each submodule flag separately.
  `blame --legacy-width` changes text only. `diff --hunk-id` and JSON share `patch.identifier` with the hunk index.
  Keep `cli/explain` read-only. Only allow listed commands and force dry-run for add.
- **A cursor names one state.** `diff --cursor` compares `HunkIndex.fingerprint` with the one in the cursor, and refuses a stale one (exit 2).
- `-S`, `-L`, hunk rows and trial merges give content away, so they ask `barred` too and list what they left out.
- **Every wrong word on the command line ends with exit code 2**, names the word and shows a command that works. A new flag stands in
  `COMMANDS` (`cli/args.blood`) with its help. Never ignore a flag.
- Keep `log -N`, `-n N`, `--limit N` and `--limit=N` on one count and duplicate check. Keep `diff --stat` graphical.
  `diff --numstat` uses `diff-stat` and both name modes use `changed-files`. Check 24 covers help and checks 24 and 34 compare output.
- Since 2.7.0, `cli/history` resolves paths relative to the final `-C`. Keep `--` as the explicit boundary. `cli/parameters` decodes Git's quoted config parameters as data.
- Keep the review ids stable. Hash the entire selected index snapshot in `record.index_tree` without creating objects. Compare both expected ids under the index lock and verify HEAD again under the ref lock. Preserve author, trailers, and the skipped-hook receipt.
- `discovery` reads worktree records without following backlinks. `stat`, `check_diff` and `pretty` render from the same object and line engines as the library. Keep CLI effects out of these files.
- Check 34 compares branch, stacked folders, config overrides, rewritten URLs, revision ranges, paths, show and whitespace diagnostics against Git. A stale reviewed commit must leave the index and HEAD unchanged.
- Bare status keeps the branch. With porcelain v1, short or NUL output, show it only with `-b` or `--branch`. Short text
  uses the current folder unless `status.relativePaths=false`. Check 30 requires an empty exit 4 for possible staged
  renames unless `--no-renames` is explicit. Check 29 covers external upstream settings and the empty exit 4 for
  `-s -b` with `status.aheadBehind` set. Keep porcelain and NUL output byte-for-byte equal to Git. Check 32 covers configured
  mailmaps and a bare repository with an unborn HEAD.
- Check 11 always covers seed 253 round 16. Use corrected dates for merge bases only if all layers have GDA2.
  Compare each candidate with the remaining bases by reachability. Keep the date slack for ahead and behind counts.
- Only walks open and verify the commit-graph. Object queries must still invalidate stale replacement refs.
  Map pack indexes larger than 64 KiB. Check 10 includes decomposed kana and Hangul.
- **`commit` finishes a merge natively (since 2.5.1).** The parents are HEAD, then `MERGE_HEAD` in its order, less the ones that another
  parent reaches (`reduce_heads`; `MERGE_MODE=no-ff` keeps all). The merge state lies in the worktree's own Git folder
  (`place.gitdir`), never in `place.common`. Clear it only after the branch has moved, `MERGE_HEAD` first. Without `-m` or `-F`,
  `MERGE_MSG` loses its comment lines; with `--no-edit` it keeps them, as in Git. Refuse paths in dispute, `--amend`, an autostash, and
  any line of `MERGE_HEAD` that does not lead to a commit. A cherry-pick or revert is still finished with Git.
- **`init` never writes over anything (since 2.5.2).** `HEAD` and `config` go through their lock files with a second look under the lock, and
  `HEAD` comes last. An empty `HEAD` counts as missing. Refuse a setting that would make another repository before the first folder is made.
  If another init creates the target between lookups, accept the directory and keep refusing a dangling link.
- **`rev-parse` ends as Git does (since 2.5.2)**: 128 with Git's words, 1 for `--verify --quiet`. Exit code 2 is only for what bgit does not
  read, and then standard output is empty, because a shim asks Git next. `Args.steps` keeps the order of flags and revisions: each flag
  counts for what follows it. Never answer from another HEAD than the one of the folder.
  Check 27 compares `--path-format=absolute`, repeatable `--git-path <path>` (including hook settings), `--show-prefix`,
  `--show-cdup`, `--is-inside-git-dir`, upstream refs and tree paths with Git.
- **The questions of scripts are byte for byte Git's (since 2.6.0)**: `config`, `remote`, `ls-files`, `for-each-ref`, `symbolic-ref`, `blame`.
  A shim asks Git next after exit code 2 or 4 with an empty standard output. So refuse before the first byte is printed, and never
  guess. They read only: a form that would write is exit code 2.
- **Where the system's config file is, only Git knows.** `system_file` (`cli/settings.blood`) gives `Known` or `Guess`. With a `Guess`, a setting
  in one of the files that could change the answer is `Unsupported`.
- **Files of the store are checked once per question.** `Store.scan` raises `gen`; `whole` runs for a pack, index or multi-pack-index only when
  its `gen` is older. After a failed bound or inflate, `stored` raises `gen` and tries once more. Check 33 cuts a pack under an open `Repo`.
- **Threads change no answer.** `Repo.look_ahead` only makes `lstat` calls ahead (`work.ahead`, 1,024 rows or more, cut between folders). `examine`
  uses them for the same index and settings and for one second. The library's other functions need no `Tasks`, because callers rely on it.
- `blame` follows `blame.c` and `diffcore-rename.c`: `trimmed` leaves the equal end out as `xdi_diff` does, and `rename.source` scores as Git does.
  Run check 32 with new seeds after each change.
- **Telemetry stays in `main`.** Only `bgit.cli` depends on `btelemetry`, never the library. `main` starts one span and finishes it on
  its one way out. `label` (`cli/args.blood`) gives a word of `COMMANDS`, `help`, `version` or nothing: never pass on a word of the
  user. It changes no answer and no exit code, and `--help` does not speak of it. The torture children run with
  `BLOODTOOLS_TELEMETRY=0`; check 26 turns it on.
- An expected "no" is `btelemetry.Outcome.ExpectedMiss` (`missed` in `cli/main.blood`): exit code 1 (`config --get`, `rev-parse --verify -q`, `symbolic-ref -q`, `ls-files --error-unmatch`, `merge-base`, `diff --quiet`/`--exit-code`, `merge-tree`/`trial-merge`) and read-only exit 128 probes (`rev-parse`, `symbolic-ref`, `branch --show-current` outside a repo). Check 26 reads the log.
- An error message never holds file content.
- No test has a tight time limit. A watchdog against a hang waits 5,000 ms or more. Check 35 alone limits a cold answer, to one second.
- Fixtures never delete: each case gets a folder of its own, and the run removes its one temporary folder at the end, whether the
  checks pass or fail.
- `git merge-tree --write-tree` writes objects. Outside a temporary repository, never run it without a scratch object folder
  (`GIT_OBJECT_DIRECTORY`).

## Before you commit

```sh
blood check && blood lint && blood test
(cd cli && blood lint)
blood build --release -o ./bgit
./bgit torture-check --all
./bgit torture-check --only 11 --seed 253 --rounds 20
./bgit torture-check --only 11 --seed 7 --rounds 20
./bgit torture-check --only 17 --seed 7 --rounds 20
./bgit torture-check --only 25 --seed 7 --rounds 20
./bgit torture-check --only 31 --seed 253 --rounds 8
./bgit torture-check --only 32 --seed 25429 --rounds 20
bsynth scan --repo . --json
```

The gate is 0 lint findings, 141 unit tests, 36/36 checks and 0 hazards. Use a new seed each time you change an answer. Put a stock Git first on `PATH`: a `git` shim that
asks bgit would compare bgit with itself.
