# bgit 2.8.0

Git repositories read and written in process: a library, a command line, and the base for a `.bext` extension. Pure Blood
`0.0.30`. Use it instead of `git` for `init`, `status`, `add`, `commit`, `log`, `show`, `diff`, `blame`, `refs`, `rev-parse`, `merge-base`
and `merge-tree`, for reading with `config`, `remote`, `ls-files`, `for-each-ref` and `symbolic-ref`, and for the local rewrites `amend`,
`reset --soft`, `stash` and `branch --prune-merged`. It never starts `git`, a hook, a filter or any other program, it cannot push, and the library declares `.Fs` and `.Scheduler`. Only the CLI links telemetry.

```sh
blood build --release -o ./bgit
./bgit init -b main app
./bgit status
./bgit add src/app.blood
./bgit commit -m "Fix the parser"
./bgit log --limit 20 main..topic
./bgit diff --stat --cached --json
./bgit merge-tree main topic --json
./bgit blame -L 10,20 src/app.blood
./bgit config --get user.name
./bgit lane-diff main topic --json
./bgit trial-merge main topic --json
./bgit stash push -m wip
./bgit torture-check --all
```

## Commands

Every command takes `-C <dir>`, `--json`, `--no-fence` and `--help`. Each relative `-C` starts in the preceding directory. An absolute directory resets the base. An empty value leaves it unchanged.
Use `--` before paths. `diff`, `show` and `log` also recognize unambiguous checkout names without it.
For a file and a branch both named `topic`, use `diff -- topic` for the file and `diff topic --` for the revision.
Path filters start in the selected directory. A revision followed by a colon uses a root-relative path unless it begins with `./` or `../`.

Set `BGIT_LOCK_FENCE=1` in the environment to disable `--no-fence` for every CLI command. The flag then returns
`refused` (exit 3) before bgit opens a repository or reads a commit message. With the variable unset or set to
`0`, the flag works as usual. The setting applies only to the CLI.

| Command | Answers like |
|---|---|
| `init [-b <branch>] [--bare] [-q] [-c <name>=<value>] [<directory>]` | `git init` |
| `explain [--json] [--] <command> [arguments]` | Diagnose the result of a command with the current files and settings |
| `status [-s\|--short\|--porcelain[=v1]] [-b\|--branch] [-z] [--no-renames] [-uno\|-unormal\|-uall] [--ignore-submodules[=all]]` | `git status --porcelain --branch` by default, or the requested format |
| `add <path>... \| -A \| -u` `[-f] [-n] [-v]` | `git add` |
| `commit -m <message> \| -F <file> [--expected-head <sha>] [--expected-tree <sha>] [--amend] [--no-edit] [--allow-empty] [--author <who>] [--date <when>] [-q]` | `git commit --no-verify`, also to finish a merge; no other hook runs either |
| `log [--oneline] [--format=<fmt>] [-<n>\|-n <count>\|--limit <count>] [-S <text>] [--grep <pattern>]... [-L <start>,<end>:<file>] [--symbols <name>] [<rev>\|<a> <b>\|<a>..<b>\|<a>...<b>]` | Git medium, short id and subject, or formatted commits; `--symbols` is bgit's own |
| `show [--oneline] [--stat\|--numstat\|--name-status\|--name-only\|--no-patch] [--format=<fmt>] [<rev>]`, `show <rev>:<path> [-o <file>]` | `git show`; a merge is compared with its first parent; `-o` writes the file to a place of its own |
| `diff [--hunk-id] [--cached] [--quiet] [--exit-code] [--shortstat] [--no-renames] [--no-color\|--color=never] [--no-ext-diff] [-p\|-u\|--patch\|-s\|--no-patch] [-z] [<rev>\|<a> <b>\|<a>..<b>\|<a>...<b>] [[--] <path>...]` | `git diff`, with exact rename detection for staged changes |
| `diff --hunk-index \| --by-symbol [--limit <n>] [--cursor <cursor>]` | one row for each hunk with the function around it, in pages; bgit's own |
| `lane-diff [--limit <n>] <base> <head>` | what a branch did since it left another: commits, files, hunks, symbols; bgit's own |
| `trial-merge [--allow-unrelated-histories] <ours> <theirs>` | `git merge-tree --write-tree -X no-renames` without a write: the tree, or each conflict with its lines |
| `amend (--no-edit \| -m <message>) [--dry-run] [--allow-local-rewrite]` | `git commit --amend` with guards; the old id is printed |
| `reset --soft [--dry-run] <rev>` | `git reset --soft`; the old id is printed |
| `stash [push [-m <message>] \| list \| show [-p] \| apply \| pop \| drop] [<stash>]` | `git stash`, on the same stack |
| `diff-stat` or `diff --numstat` (same arguments as `diff`) | `git diff --numstat` with the same rename rules as `diff` |
| `diff --name-only` (same arguments as `diff`) | `git diff --name-only` with the same rename rules as `diff` |
| `diff --name-status` or `changed-files` (as `diff`) | `git diff --name-status` with the same rename rules as `diff` |
| `diff --stat` | Git's graph and totals for a non-interactive 80-column display |
| `diff --check` | added-line whitespace and conflict markers, exit 2 for issues |
| `branch --show-current` | the branch, even before a commit, or no output for detached HEAD |
| `branch --prune-merged [--base <rev>] [--dry-run]` | `git branch -d` for each local branch that `<base>` has, with guards |
| `worktree list --json` | main checkout first, then linked checkouts in path order |
| `refs [<folder>]` | `git show-ref` |
| `rev-parse [<flag>...] [<rev>...]` | `git rev-parse`, for the flags and revisions below |
| `merge-base [--all \| --is-ancestor] <a> <b>` | `git merge-base` |
| `blame [--legacy-width] [-L <start>,<end>] [<rev>] [--] <file>` | `git blame` |
| `config [--worktree\|--local\|--global\|--system] [--bool\|--int] [--default <value>] [-z] [--get] <name>`, `--get-all <name>`, `--get-regexp <pattern>`, `--list` | `git config`, reading only |
| `ls-files [-c] [-o] [-m] [-d] [-i] [-s] [-u] [--exclude-standard] [--full-name] [-z] [--error-unmatch] [--deduplicate] [--] [<path>...]` | `git ls-files` |
| `for-each-ref [--format=<format>] [--count=<n>] [--sort=[-]<key>]... [<pattern>...]` | `git for-each-ref` |
| `remote [-v]`, `remote get-url [--push] <name>` | `git remote` |
| `symbolic-ref [--short] [-q] <name>` | `git symbolic-ref`, reading only |
| `merge-tree [--allow-unrelated-histories] [<base>] <ours> <theirs>` | `git merge-tree --write-tree -X no-renames`: the tree, then a kind and a path for each conflict |
| `torture-check [--all] [--only <n>] [--seed <n>] [--rounds <n>]` | the 36 checks below |
| `call <function> <json>` | what a `.bext` extension answers |

`log -5`, `log -n 5`, `log --limit 5` and `log --limit=5` each show up to five commits. The default is 50.
Give the count once. Missing, invalid or repeated counts exit 2. `diff --stat` and `diff --numstat` share the JSON counts of `diff-stat`.
Choose one diff output mode. `--cached` and `--staged` compare the index with a revision, defaulting to HEAD.
`diff a...b` starts at a merge base. `log a...b` shows commits unique to either side. `log a b` walks both histories.
`diff a:file b:file` compares the same path in two commits. `diff` and `show` accept `--full-index` for full patch ids.
For `show` and `log`, formats include `%H`, `%h`, `%an`, `%ae`, `%ad`, `%aI`, `%at`, `%P`, `%p`, `%s`, `%B`, `%n`, `%x09` and `%%`.
`show -s` omits the patch. `--oneline` keeps the full log JSON.

For a staged move, `diff --cached` pairs a deleted and an added path with the same object ID and file type.
For each destination in path order, bgit checks the first 100 unused sources in path order.
It picks the first source with the same filename, or the first source if none of those 100 match.
It prints `R100` with both paths in `--name-status` and only the destination in `--name-only`.
`--numstat` and `--stat` show the move once. They keep shared directories and filenames outside the braces.
Moving `a/f` to `a/b/f` prints `a/{ => b}/f`. The reverse prints `a/{b => }/f`.
JSON uses `old_path` for the source and `path` for the destination.
Patch JSON lists these pairs in `renames.files`. Use `--no-renames` for separate deletions and additions.
Filtering happens before pairing. A path filter that selects only one side shows that side alone.

Run `bgit explain --json -- status` or replace `status` with the original command and arguments.
It checks the current state without keeping a command history. A diagnosis exits 0 and returns `exit_code`,
`reason_code`, `feature`, `message` and a suggested `git_command` (null on success). For example, a config
include can give exit 4, `unsupported`, `include.path` and `git status`. A refusal gives exit 3 and a safe
inspection command. `add` runs in dry-run mode. Other writes are refused before dispatch.
Place `--json` before the target command. Options after the target belong to that command.

Bare `bgit status` includes the branch. With `--porcelain`, `--porcelain=v1`, `--short`, `-s` or `-z`, add `-b` or `--branch`
for the `##` line. Porcelain and NUL output use paths from the repository root. Short text uses paths from the current folder
unless `status.relativePaths=false`. Short status supports default terminal colors and disabled color. Forced color and `status.branch`
require Git (exit 4). When `status.aheadBehind` is set, `-s -b` also exits 4 with empty stdout.
For example, Git can show `[different]` instead of a count. This setting has no effect on `--porcelain -b` or `-s -z -b`.
For a submodule, `status --short` uses `M` for a different checked-out commit, `m` for tracked edits and `?`
for untracked files, in that order of precedence. Porcelain uses `M` for all three.
JSON gives each changed gitlink an `entries[].submodule` object when the index has the submodule.
`modified` and `untracked` include changes in nested submodules. Both can be true. `dirty` is true if either is true.
A missing submodule directory has worktree status `D` and all four flags are false. There is no checkout to compare.
`head_mismatch` compares its checked-out commit with the index. `-uno` excludes untracked files.
A tracked edit alone adds `-dirty` to the patch and counts as zero inserted and zero deleted lines.
JSON keeps branch information and root-relative paths, with separate staged additions and deletions.
With both staged deletions and additions, bgit exits 4 before printing text so Git can detect renames.
Use `--no-renames` to see separate deletions and additions. Configured copy detection also needs Git unless
`--no-renames` is set. Porcelain versions other than v1 exit 2.

Short flags combine as in Git: `status -sb`, `-sz`, `-sbz`, `-suno`, `ls-files -mo`. A mode of `-u` ends the word.

An empty `diff`, `log` or `show` path filter result is successful. A missing file specified as `show HEAD:file` is an error.
For commands that bgit does not have, such as `rebase`, the error points to Git.

On macOS with `core.precomposeunicode`, status composes supported Latin letters, voiced and semi-voiced kana and modern
Hangul syllables. Other unsupported combining sequences still give an error.

`bgit <command> --help` has the flags, the JSON fields and an example of each command. Help and version requests still
check for unknown and repeated flags. When opening a repository, `-C` must name a directory. A file gives exit code 2.

Exit codes: 0 done; 1 no (conflicts, no merge base, a setting that nobody set, a failed check); 2 a bad flag, or a path, revision or repository that does
not exist; 3 refused (the fence, nothing staged, paths in dispute, ignored files); 4 no answer (`index.lock` is held, a broken
repository, a setting that bgit does not follow). `rev-parse` and `symbolic-ref` also end with 128 where Git does.

Unknown flags and repeated single-use options exit 2. The
message names the word and shows a command that works. `-C`, `-m`, `init -c` and `rev-parse --git-path` may repeat. Each `-m` adds a paragraph. `-F` stands once.

To make, list or remove worktrees, use `bsap`: `bsap create <repo> <dest> --branch <name>`,
`bsap list <repo>`, `bsap remove <worktree>`. bgit works inside the worktrees that `bsap` or `git worktree` made. Push, fetch,
checkout, `reset --mixed` and `--hard`, new branches, merge and rebase are Git's.

### Review and commit

Run `bgit status --json` once. The existing `branch`, `head`, `upstream` (including ahead and behind), `clean`, `entries` and `count` fields stay available.
`head_tree` identifies the committed tree. `index_id` is the index file checksum or null when absent or disabled.
`index_tree` is the tree that Git would write for the full index, or null during conflicts. Computing it writes no objects.
`staged` lists paths with status and six-digit `old_mode` and `new_mode`. A missing side has mode `000000`.
`withheld` and `withheld_count` describe displayed paths blocked by the name fence.
`ignored_count` counts ignored entries encountered during untracked discovery. A skipped directory counts once. Use `-uall` to descend into untracked folders.
A path filter narrows the lists. Review without filters before approving a whole tree.

```sh
bgit commit --expected-head "$reviewed_head" --expected-tree "$reviewed_index_tree" -m "Fix the parser" --json
```

Supply full ids from that review. For unborn HEAD use 40 zeros. Both checks run under the index lock before object writes.
A mismatch exits 2 and leaves refs and index unchanged. The ref transaction checks HEAD again before publication.
The receipt includes the full `commit`, seven-character `short_sha`, `tree`, `parents`, `author` and final colon-delimited `trailers` in order.
Amend preserves the original author and date unless overridden. Hooks never run. Check `hooks_run` and `hooks_skipped`.

`worktree list --json` returns `count` and `worktrees` with `path`, `head`, full `branch` or null, and `bare`.
`log --json` keeps `tip`, `base`, `commits`, `count` and `truncated`. Patch JSON keeps `encoding`, `content` and `withheld`.
`diff --check --json` reports `clean` and `diagnostics`. Commit JSON from `show` keeps `sha`, `tree`, `parents`, identities, dates, subject, message and `diff`.
Stat and name modes add `stat` or `changes` to that object.

### Hunk IDs and pages

`diff --json` includes `hunks` with each `id`, `path` and zero-based byte `offset` of the `@@` header
in the decoded patch. `diff --hunk-id` adds a `hunk-id <id>` line before each header in text output.
Omit the flag for an ordinary patch. Both forms use the hunk index hash of the path and changed lines.
Repeated edits in one file get suffixes such as `-2`. Binary and withheld files give no IDs.

`diff --hunk-index` gives one row for each hunk without its text: where it is, how many lines it adds and deletes, the innermost
function, type or other symbol around it, and an `anchor`, which is its first changed line. `--by-symbol` gathers the same rows by symbol.

- `id` stays the same when a hunk only moves, so it finds the same change in another comparison.
- `--limit` sets the rows of a page (default 50). `next_cursor` names the next page: `--cursor bcur_v1_...`, with the same question.
- A cursor is opaque and holds as long as the comparison gives the same hunks. After a change it is refused with exit code 2, and
  no page mixes two states.

```sh
bgit diff --hunk-index --limit 20 --json main...topic
bgit diff --hunk-index --limit 20 --json --cursor "$next_cursor" main...topic
```

JSON: `{"files":[{"path","status","hunks":[{"id","symbol","kind","old_start","old_lines","new_start","new_lines","added","deleted","anchor"}]}],"count","total","offset","next_cursor","withheld"}`.
With `--by-symbol`, `symbols` stands in place of `files`.

### Deep `log`

- `-S <text>` finds the commits that change how often the text stands in a file, as `git log -S`. Merges do not count.
- `--grep <pattern>` takes basic regular expressions and may repeat; one match is enough.
- `-L <start>,<end>:<file>` or `<start>,+<count>` follows lines through the history and prints their patch in each commit as Git 2.54 and later
  do. Renames of the whole file are followed. Where a merge itself changes the lines, there is no answer (exit code 4).
- `--symbols <name>` finds the commits that change a line of a function, a type or another symbol of this name.
- A file that looks like a secret is not searched. It stands under `withheld`.

### `lane-diff` and `trial-merge`

Both only read. `lane-diff main topic` starts at the merge base, as `diff main...topic` does. It counts commits on both sides, and names
the symbols that `topic` adds, changes or deletes. `--limit` cuts the list of commits and never the counts.

`trial-merge main topic` merges in memory: no file, object or ref is written. A clean merge prints the id of the tree that
`git merge-tree --write-tree -X no-renames` gives. Conflicts end with exit code 1, and each one has its kind, its path and its lines between the
markers. Renames are not detected, so a renamed file can show a conflict that `git merge` would not have.

### `show -o`

`show HEAD~2:src/app.blood -o old.blood` writes one file of a commit. The path is relative to `-C`, and its folder has to exist. bgit refuses
(exit code 3) a secret on either side, a link, a Git folder, a place outside the checkout and a file that exists. `--no-fence`,
`--allow-outside` and `--force` permit the secret, the place and the replacement. Nothing permits a Git folder or a link.

### Local rewrites

`amend`, `reset --soft`, `stash` and `branch --prune-merged` change this repository only. None of them can reach a remote. Each one has
`--dry-run`. The answer has the old id and the command that brings the old state back (`restore`); after `stash push` that is `stash pop`.

- **`amend`** replaces the last commit with one of the index. On a protected branch, or when a ref of a remote has the commit, it is refused
  (exit code 3) without `--allow-local-rewrite`. `commit --amend` has no such guard.
- **Protected** are `main`, `master`, `trunk`, `develop` and the default branch of each remote.
- **`reset --soft`** moves the branch and leaves the index and the files. `ORIG_HEAD` and the logs are written as Git writes them. It also works
  on a protected branch; `pushed` says whether a remote has the old commit. `--mixed` and `--hard` are Git's.
- **`stash`** uses Git's stack (`refs/stash` and its log): `git stash` reads what bgit writes, and the other way round. Untracked files
  stay. `apply` and `pop` merge in memory first and write only when nothing is in the way: they never leave a conflict. A changed secret
  stops `push` (exit code 3). Filters, `ident`, CRLF, changed submodules or `.gitattributes`, and a stash with untracked files are left to Git (exit code 4).
- **`branch --prune-merged`** deletes a local branch only when `--base` (default `main`, else `master`, else `HEAD`) has every commit of it.
  It keeps protected branches, the base, and each branch that a checkout or an unfinished rebase or bisect uses. `kept` says why. The
  settings `branch.<name>.*` stay, so a restored branch still follows its upstream.

### `init`

`init` makes the repository that `git init` makes: the same folders, `HEAD`, `config`, `description` and `info/exclude`, with the same
modes. It tries out what the disk can do (`core.filemode`, `core.ignorecase`, `core.symlinks` and, on macOS,
`core.precomposeunicode`), as Git does.

- The first branch is the one of `-b`, then `init.defaultBranch`, then `master`. The setting comes from `-c init.defaultBranch=<name>`,
  the environment (`GIT_CONFIG_COUNT`) or Git's files; `GIT_CONFIG_GLOBAL`, `GIT_CONFIG_SYSTEM`, `GIT_CONFIG_NOSYSTEM` and includes count.
- **In a repository that is there already, nothing is written over.** `HEAD`, `config`, refs and objects stay byte for byte. Only missing
  folders, `description` and `info/exclude` come back. `-b` is then ignored with a warning, as in Git.
- `HEAD` is written last. What a crash leaves is no repository yet, and the next `init` completes it. The new files are not synced.
- `hooks/` is empty: no sample hooks. Git's hint about the name `master` is not printed.
- `--bare` on the Git folder of a checkout is refused (exit code 3). Git would turn it into a bare repository.
- With `init.templateDir`, `GIT_TEMPLATE_DIR`, SHA-256, reftable or `core.sharedRepository`, bgit makes nothing (exit code 4).

JSON: `{"git_dir","top","bare","branch","reinitialized","branch_ignored","elapsed_us"}`. `top` is null for a bare repository.

### `rev-parse`

`rev-parse` prints what `git rev-parse` prints, one line for each flag and revision, in their order: a flag such as `--abbrev-ref`
counts for what follows it. It works in checkouts, their subfolders, linked worktrees, submodules, bare repositories and Git folders.

- Flags: `--show-toplevel`, `--git-dir`, `--absolute-git-dir`, `--git-common-dir`, `--is-inside-work-tree`, `--is-bare-repository`,
  `--is-inside-git-dir`, `--is-shallow-repository`, `--show-object-format[=storage|input|output]`, `--show-prefix`, `--show-cdup`, `--show-superproject-working-tree`, `--abbrev-ref`, `--abbrev-ref=strict`, `--abbrev-ref=loose`, `--symbolic-full-name`,
  `--symbolic`, `--short`, `--short=<n>`, `--verify`, `-q`, `--end-of-options`.
- `--end-of-options` is printed too, except behind `--verify` or `--short`, as in Git. In one word, `--git-path=<path>` is no flag for Git:
  it prints the word back, and so does bgit. Write `--git-path <path>`.
- `--path-format=absolute` applies to the Git directories and paths that follow. Repeat `--git-path <path>` to locate several
  files. In linked worktrees, `index` and `logs/HEAD` are local and `objects` is shared. Hook paths honor `core.hooksPath`.
  Absolute paths resolve links through the last existing component, even when the hook is missing. In the Git directory
  itself, `--git-path ''` prints `./`. With absolute formatting there, the empty path gives exit 128.
- `@{u}` or `@{upstream}` names the current branch's upstream, `topic@{u}` that of `topic`; `~<n>`, `^{tree}` or `:<path>` may follow. Use `HEAD:src/app.blood` for a blob id, `HEAD:src` for a tree
  or `HEAD:` for the root tree. Paths start at the checkout root unless they start with `./` or `../`. A final slash requires a tree.
  A range can start with a tree path, so bgit leaves ambiguous double dots such as `HEAD:..HEAD` and `HEAD:a..b` to Git.
- Revisions: a full or short id, a ref, `HEAD`, `@`, with `~<n>`, `^<n>`, `^{commit}`, `^{tree}`, `^{blob}`, `^{tag}`, `^{object}` and `^{}`
  behind it. An annotated tag gives its own id; `v1^{}` gives the commit.
- `--short` gives 7 digits, more in a repository with 16,384 packed objects or more, and more where another object starts with the same
  ones. `core.abbrev` counts. `--short=<n>` takes 4 to 40; as in Git, a smaller number means 4 and a larger one 40. It implies `--verify`.
- **The exit codes are Git's**: 128 with Git's words where Git gives up (no repository, no such revision, no commit yet, no
  checkout), and 1 without a word for `--verify --quiet`. In a repository without a commit, `--abbrev-ref HEAD` prints `HEAD` and ends
  with 128.
- **Exit code 2 means: ask Git.** Ranges, `:path`, `@{<n>}`, `^{/text}`, patterns, `--`, an ambiguous short id and every other flag end
  with it, and nothing is on standard output. In the Git folder of a linked worktree (`.git/worktrees/<name>`), it is exit code 4.
- `GIT_CEILING_DIRECTORIES` counts here. The other commands do not read it.

JSON: `{"results":[{"arg","value"}],"count"}`. `value` is text, true or false, or null where Git prints nothing.

### `config`, `remote`, `ls-files`, `for-each-ref`, `symbolic-ref`, `merge-base`

These print what Git prints, byte for byte, and never write. **Exit code 2 or 4 with nothing on standard output means: ask Git.** A
write (`config a.b c`, `remote add`, `symbolic-ref HEAD <ref>`), a flag, a field or a pattern that bgit does not read ends like this.
`GIT_CEILING_DIRECTORIES` counts. With `GIT_DIR` and its like there is no answer (exit code 4).

- `config` reads the files of the system and the user with their includes, the repository's, `config.worktree` then `GIT_CONFIG_COUNT` with indexed keys and values, then Git-quoted `GIT_CONFIG_PARAMETERS`.
  `--worktree`, `--local`, `--global` and `--system` read one file without includes. Nobody set it: exit code 1. It works outside a repository.
  `includeIf` works with `gitdir`, `gitdir/i` and `onbranch`; another condition gives exit code 4. `--get-regexp` takes letters,
  digits, `. * + ? ^ $ | ( ) [ ]` and escaped signs.
- **Git knows since its build where the system's file is; bgit does not.** On macOS, and on Linux with a second Git in `/usr/local` or
  Homebrew, bgit looks at the usual places. When one of these files could change the answer, it ends with exit code 4.
  `GIT_CONFIG_SYSTEM` or `GIT_CONFIG_NOSYSTEM` settles it.
- `remote -v` and `remote get-url` use the longest matching `insteadOf` and `pushInsteadOf` prefixes. An explicit push URL overrides `pushInsteadOf`.
  `config --get` still returns the stored value. Missing URLs and partial clone listings can require Git.
- `ls-files` starts at the folder of `-C`: it lists what is below, and takes and prints paths relative to it; `--full-name` prints them from
  the top. `-c`, `-o`, `-m`, `-d`, `-i`, `-s` and `-u` combine as in Git, and a file that two of them ask for stands there twice (unless
  `--deduplicate` is given without `-s` or `-u`). `-i` needs
  `--exclude-standard` and `-c` or `-o`, else the exit code is 128. With `--error-unmatch`, a path that names nothing gives exit code 1.
  There is no pathspec magic (`:/a`). `core.quotePath` counts.
- `for-each-ref --format` knows `refname`, `objectname` (`:short`, `:short=<n>`), `objecttype`, `parent` (`:short`, `:short=<n>`), `HEAD`, `upstream` (also `:track` and `:trackshort`), `subject`, the names
  and addresses of author, committer and tagger, and the four dates in the forms `:iso8601`, `:iso-strict`, `:short`, `:unix` and `:raw`.
  `:short` and `:lstrip=<n>` work for ref names. `--sort` takes `refname`, `objectname` or a date, with `-` for the other way round, and may repeat.
  For upstream output here or in `status`, external `remote.*.fetch` or `branch.*` settings cause exit 4. Git can then apply the
  system, user or environment settings.
- `merge-base --is-ancestor <a> <b>` prints nothing: exit code 0 when `<b>` has `<a>` in its history, else 1.
- `status -z` ends each line with a NUL byte and quotes no path. `--ignore-submodules=all` leaves submodules out as Git does, **also a new
  commit of a submodule that is staged**. Without the flag such a commit shows, whatever `.gitmodules` says. When a submodule has changes that
  are not staged and `submodule.<name>.ignore` or `diff.ignoreSubmodules` may hide them, `status` ends with exit code 4.

JSON: `config` `{"entries":[{"key","value"}],"count"}`; `remote` `{"remotes":[{"name","fetch","push":[]}],"count"}`; `get-url`
`{"name","url"}`; `ls-files` `{"files":[],"count","unmatched":[]}`, with `-s` or `-u` also `entries` `[{"path","mode","sha","stage"}]`; `for-each-ref`
`{"refs":[{"refname","short","sha","type","upstream","current","subject","date"}],"count"}`; `symbolic-ref` `{"name","target"}` (or `{"error":{"code","message"}}` on miss, including with `-q`); `--is-ancestor` `{"is_ancestor"}`.

### `blame`

`blame` finds the commit of each line as `git blame` does: from the newest commit back, through merges and renames of the whole file.
It stops as soon as every line has its commit, so `-L 10,20` is the cheap question.

- `-L` takes `<start>,<end>`, `<start>,+<n>`, `<start>,-<n>`, `<start>,` and `,<end>`. `<file>` is relative to `-C`.
- Without a revision the file of the checkout counts. A line that is not committed stands under zeros as `Not Committed Yet`.
- The checkout's `.mailmap` counts. A bare repository uses `HEAD:.mailmap` when HEAD exists. With an unborn HEAD,
  an explicit revision still works. `mailmap.file` or `mailmap.blob` leaves the answer to Git (exit 4).
  `^` stands before a commit without a parent.
- The content of a secret file is refused (exit code 3).
- With a `blame.*` setting, a `textconv`, `diff.indentHeuristic` or another `diff.algorithm` than `myers`, ask Git (exit code 4).

JSON: `{"path","lines","ranges":[{"commit","path","source_line","line","count"}],"commits":[{"sha","author","email","date","subject","boundary"}],"content":[]}`.

### `add`

`add` reads the files, writes new content as loose objects and replaces the index. New, changed and deleted files, folders,
quoted patterns, `.gitignore`, the executable bit, symbolic links, line ends and linked worktrees work as with Git. When anything
fails, nothing is staged and no object stays behind.

- A secret file, or one with a second hard link, is refused when you name it (exit code 3). When a folder, a pattern, `-A` or `-u`
  meets it, it is left out and listed as `withheld`. With the fence unlocked, `--no-fence` stages it.
- No filter runs. A file with a `filter` attribute, such as Git LFS, is refused or withheld in the same way (exit code 4).

### `commit`

`commit` makes the trees, the commit and the lines in the logs that Git would make: with the same dates the commit has the same id.

- **No hook runs**, with or without `--no-verify`. The answer names the ones that were skipped. Run their checks yourself.
- **The author is the one that Git's configuration sets for the repository.** The order is Git's: `--author`, `GIT_AUTHOR_NAME`
  and `GIT_AUTHOR_EMAIL`, `author.*`, `user.*`, `EMAIL`; `include` and `includeIf` in the user's files count. Without a name and an
  address there is no commit (exit code 2); bgit makes none up.
- **The message comes from `-m` or from a file: `-F <file>`, `--file <file>`, or `-F -` for standard input.** The path is relative
  to `-C`, links are followed, and `commit.cleanup` counts as with Git. `-F` stands once and not together with `-m`. Those two, a
  file that cannot be read and an empty message end with exit code 2. The text goes into the repository, so the fence counts as it
  does for `add`: a file that looks like a secret, a link to one and a second hard link are refused (exit code 3) without
  `--no-fence`. The lock also applies to `-F`. A message that is not UTF-8 is `unsupported` (exit code 4).
- **There is no push**, so there is no force-push.
- An empty commit needs `--allow-empty`. Paths in dispute and an unfinished cherry-pick or revert always stop a commit (exit code 3).
  Use `bgit add` to stage a resolution. It uses binary search to find the affected stages even in a large merge.
- Before writing a tree, bgit reads each distinct changed file or symlink object from the object store and verifies its
  type and ID. A missing, damaged or non-blob object stops the commit with exit code 4. Submodule entries point to commits
  in other repositories and are exempt.

JSON: `{"commit","short_sha","trailers":[],"tree","branch","parent","parents":[],"files_staged","author","subject","hooks_run":false,"hooks_skipped":[],"elapsed_us"}`. `parent` is the first of `parents`.

#### Finish a merge

Since 2.5.1 `commit` finishes a merge that `git merge` left open, after conflicts or with `--no-commit`, in the repository itself and
in a linked worktree, which has a `MERGE_HEAD` of its own:

```sh
git merge topic            # stops: conflicts
bgit add src/app.blood     # the settled file
bgit commit -m "Merge topic"
```

- The parents are HEAD's commit and then the commits of `MERGE_HEAD` in their order, also more than two. Each line of `MERGE_HEAD`
  has to be a full id that leads to a commit in the object store. Anything else is `corrupt` (exit code 4).
- As in Git, a parent that another parent reaches is left out, unless `MERGE_MODE` says `no-ff` (`git merge --no-ff`). A merged signed
  tag goes into the commit as `mergetag`.
- A merge is never an empty commit: it needs no `--allow-empty` when its tree is HEAD's.
- Without `-m` or `-F`, the message is the one that `git merge` left in `MERGE_MSG`. Its comment lines (`# Conflicts:`) go, as they do when
  `git commit` closes its editor. **With `--no-edit` they stay, because `git commit --no-edit` keeps them.** `core.commentChar`,
  `core.commentString` and `commit.cleanup` count.
- Paths in dispute and `--amend` stop it (exit code 3), and the merge stays as it was.
- When the branch has moved, `MERGE_HEAD`, `MERGE_MSG`, `MERGE_MODE`, `MERGE_LABELS`, `SQUASH_MSG` and `AUTO_MERGE` go.

### How a write reaches the disk

Every write to the index takes `index.lock`. A commit also takes the worktree's `HEAD.lock` and, on a branch, the shared branch lock.
This keeps HEAD on that branch through the final rename. The locks use `O_CREAT|O_EXCL`. An existing lock stops the write
immediately (exit code 4). bgit leaves that lock in place. Every new file is written under another name. Then all of them are sent to the disk together
(`F_BARRIERFSYNC` on macOS, `fdatasync` on Linux), and only then renamed: objects first, the index or the branch last. A crash
leaves the old state or the new one. `stash` has its commit in the stack before it changes the first file, so a crash loses no work.

## Local telemetry

Each call of the program appends one line to a local log with [`btelemetry`](https://github.com/vilmerfrost/btelemetry): the time, `bgit`,
the name of the command, the name of the project folder, microseconds, the peak of memory, the bytes on standard output, an estimate
of their tokens, and the exit code. It never holds arguments, paths, messages or output, and nothing is sent anywhere. A call without
a command is `help` or `version`; a word that is no command is left out. The answer and the exit code never depend on the log.

Some questions have "no" as a normal answer: `config --get` of a name that nobody set, `rev-parse` (exit 1 for `--verify -q` and exit 128 for absent refs, detached/unborn probes or missing checkouts), `ls-files --error-unmatch`,
`symbolic-ref` (exit 1 for `-q` and exit 128 for detached HEAD or missing refs), `branch --show-current` outside a repository, `merge-base`, `merge-base --is-ancestor`, `diff --quiet` / `--exit-code`, and conflicts in `merge-tree` and `trial-merge`. Their exit codes stay unchanged (1 or 128), and the log
calls the outcome `expected_miss` and not an error.

```json
{"ts":1798537000,"tool":"bgit","cmd":"status","project":"app","us":2150,"rss_kb":4208,"out_bytes":184,"est_tokens":46,"exit":0}
```

Run `bloodtools stats --tool bgit` to read it. The log is `$XDG_CACHE_HOME/bloodtools/telemetry.jsonl` or
`~/.cache/bloodtools/telemetry.jsonl`; `BLOODTOOLS_TELEMETRY_FILE` names another file. `BLOODTOOLS_TELEMETRY=0` or
`BLOODTOOLS_NO_TELEMETRY=1` turns it off, also for folders whose name is confidential. The library records nothing.

## Link the library

```blood
Package {
    name: "app"
    version: "0.1.0"
    entry: "app.main"
    caps: [.Fs, .Scheduler, .Stdio]
    deps: [
        Dep {
            name: "bgit"
            source: .Git { url: "https://github.com/vilmerfrost/bgit.git", rev: "<40-digit commit>" }
            caps: [.Fs, .Scheduler]
        }
    ]
    grants: [Grant { source: .Git { url: "https://github.com/vilmerfrost/bsafe.git" }, via: ["bgit", "bsafe"], caps: [.Fs] }]
}
```

`bgit` links [`bsafe`](https://github.com/vilmerfrost/bsafe), the shared pure-Blood secret-fence library. Run `blood pkg lock` after adding it to your `package.blood`.

```blood
namespace app

fn report(mut r: bgit.Repo) needs { std.sys.Fs, std.sys.Stdio } fails { bgit.GitError, std.sys.IoError } {
    for c in r.log(bgit.LogOptions { limit: 10 })?.commits { std.sys.Stdio.write_out("${c.oid.hex()} ${c.subject}\n")? }
    let m = r.merge_tree("main", "topic")?
    for c in m.conflicts { std.sys.Stdio.write_out("${c.kind.slug()} ${c.path}\n")? }
    if r.file_in(m.tree, "README.md")? is .Some(f) { std.sys.Stdio.write_out("the merged file has ${f.data.len()} bytes\n")? }
}

pub fn main() {
    provide { std.sys.Host } {
        try {
            let r = bgit.open(".", bgit.Options {})?
            defer bgit.close(move r)
            report(mut r)?
        } catch {
            bgit.GitError { code, message } => std.sys.Stdio.eprintln("${code.slug()}: $message")
            std.sys.IoError { kind, .. } => std.sys.Stdio.eprintln("cannot write: $kind")
        }
    }
}
```

`status` and comparisons with the checkout look at one file after another. In a checkout with 1,024 files or more, call
`r.look_ahead()` right before one of them: with `std.tasks.PoolTasks` it looks at the files from many threads. The program does so.

Keep one `Repo` open for many questions. Each question first looks for what has changed on the disk, so the answers stay
right while others commit, repack or prune. A `Repo` is linear: hand it to `bgit.close` once.

### API

All functions say `needs { std.sys.Fs } fails { bgit.GitError }`, unless a line below says otherwise.

| Function | Gives |
|---|---|
| `bgit.open(path, move options) -> Repo`, `bgit.close(move r)` | the repository around `path`; `close` cannot fail |
| `Options { settings: str = "", fence: Option<FencePolicy>, staged_renames: bool = false, hunk_ids: bool = false }` | `settings`: the folder with the user's `git/ignore` and `git/attributes`; the fence is on by default |
| `init(path, InitOptions { bare, branch, user }) -> Initialized` | make a repository, or find it there: `gitdir`, `top`, `bare`, `branch`, `fresh` |
| `r.resolve(rev) -> Oid`, `r.head() -> Head`, `r.refs(folder) -> Vec<Named>` | a commit; the branch and its commit; refs with their ids, and what annotated tags lead to |
| `r.object(rev) -> Option<Found>`, `r.short_id(oid, least) -> str` | any object as `rev-parse` names it, a tag by its own id; its first digits |
| `r.log_ids(log) -> Vec<str>` | unique short ids in log order, using the store opened by `r.log` |
| `r.ref_names(name) -> Vec<str>`, `r.short_ref(full, strict) -> str`, `r.whereabouts(path) -> Where` | full and short ref names; where a folder lies in the repository |
| `r.log(LogOptions { tip, base, second, symmetric, paths, limit }) -> Log` | commits, the newest first |
| `r.log_where(log, LogFilter { pickaxe, symbol }, says) -> Log` | only commits that change how often a text stands there, or a symbol, and whose message `says` accepts |
| `r.log_lines(log, lines, path) -> Log`, `r.log_lines_with(log, lines, path, abbrev) -> Log` | the history of some lines; `LogEntry.path` and `.patch` with optional `core.abbrev` |
| `r.hunks(range, paths) -> HunkIndex` | `files` with their `hunks` and `symbols`; `totals()`, and `fingerprint()` for a cursor |
| `r.lane(base, head, paths, limit) -> Lane` | commits, distances and hunks of a branch since the merge base |
| `r.trial_merge(ours, theirs, unrelated) -> Trial` | a merge in memory with the lines in dispute |
| `r.merge_bases(a, b) -> Vec<Oid>`, `r.merge_base(a, b) -> Option<Oid>`, `r.ahead_behind(a, b) -> (u64, u64)` | common ancestors and distances |
| `r.merge_tree(ours, theirs) -> Merge`, `r.merge_tree_over(base, ours, theirs) -> Merge` | the merged tree, its conflicts, the files that merged; `Merge.is_clean()` |
| `r.merge_tree_unrelated(ours, theirs) -> Merge` | as `merge_tree`, also for commits without a common ancestor, which `merge_tree` refuses |
| `r.file_in(tree, path) -> Option<File>` | a file of any tree, also of the last merge |
| `r.current_branch()`, `r.worktrees()` | current branch and checkout records |
| `r.show_paths(rev, paths, include_patch)`, `r.commit_text(oid)`, `render.pretty` | selected commit, raw message and formatting |
| `r.show(rev) -> Shown`, `r.show_file(rev, path) -> File` | a commit with its patch; a file |
| `r.diff(range, paths) -> Diff`, `r.diff_stat(range, paths) -> DiffStat`, `r.changed_files(range, paths) -> Vec<Changed>` | patch text, counts and names. Enable `staged_renames` for exact pairs and `hunk_ids` for `Diff.hunks` |
| `r.diff_check(range, paths)`, `r.patch_for(range, paths, short)`, `r.patch_with(range, paths, short, abbrev)`, `render.graph` | diagnostics, optional short patch ids (respecting `core.abbrev`) and visual stats |
| `Range`: `.Checkout`, `.Staged`, `.Cached { rev }`, `.Single { rev }`, `.Since { rev }`, `.Between { from, to }`, `.Fork { from, to }` | the two sides |
| `r.status(StatusOptions { paths, untracked, submodules, manifest }) -> Status` | branch, upstream, changes, untracked files, separate additions and deletions. Set `manifest: true` for staged modes, tree and withheld paths. `Status.is_clean()` |
| `render.status_lines(s, StatusFormat { branch, nul, open, color }, mut out)` | optional header, NUL termination and unescaped non-ASCII bytes. `status_text` and `status_nul` keep the header |
| `r.look_ahead()` | look at a large checkout from many threads for the next question; changes no answer. Also needs `std.tasks.Tasks` |
| `r.blame(BlameOptions { path, rev, lines }) -> Blame` | `pieces` of lines with their commit, path and line there; the `commits`; the text. `r.unique_ids(oids, least)` gives short ids |
| `r.is_ancestor(old, new) -> bool`, `r.symref(name) -> Symref` | whether one commit leads to another; what a symbolic ref names |
| `r.ref_rows(RefQuery { patterns, limit, sort, ... }) -> Vec<RefRow>` | refs with short names, short ids, types, upstreams, distances, subjects and people, as far as asked |
| `r.listed(ListOptions { picks, cached, others, ... })` | every form of `ls-files` |
| `r.tracked(picks, once) -> Tracked`, `r.has_module(path) -> bool` | the paths of the index that match; whether it has a submodule there |
| `bgit.config.file(path) -> Option<Vec<Entry>>` | the settings of one file of Git's configuration |
| `r.absent(path, revs) -> bool` | whether no file or folder of this name is in the checkout, the index, `HEAD` or `revs` |
| `r.add(AddOptions { paths, all, update, force, dry_run, user }) -> Added` | stage files; `files` that changed, `withheld` ones with the reason. Also needs `bgit.System` |
| `r.commit(CommitOptions { expected_head, expected_tree, message, now, amend, allow_empty, author, env_author, committer, user, unsigned, no_edit, dry_run }) -> Committed` | commit the index, or finish a merge; `oid`, `tree`, `branch`, `parents`, `files`, and the `hooks` that did not run. Also needs `bgit.System` |
| `r.save(data, executable, to, SaveOptions { force, outside }) -> Saved` | write one file of the checkout, behind the fence |
| `r.amend(AmendOptions { commit, rewrite }) -> Amended` | amend with the guards; `old`, `done`, `pushed`, `protected`. Also needs `bgit.System` |
| `r.reset_soft(ResetOptions { rev, expected_head, dry_run, now, committer, user }) -> Reset` | move the branch; `old`, `new`, `left`, `pushed`. Also needs `bgit.System` |
| `r.prune_merged(base, dry_run) -> Pruned` | delete merged local branches; `deleted` and `kept`, each with a reason. Also needs `bgit.System` |
| `r.stashes()`, `r.stash_range(n)` | the stack; an entry and the `Range` of its patch |
| `r.stash_push(StashOptions { message, dry_run, now, author, committer, user }) -> Stashed`, `r.stash_apply(n, user, dry_run) -> Applied`, `r.stash_drop(n, expected, dry_run) -> StashEntry` | put changes away, take them back, drop an entry. Also need `bgit.System` |
| `r.ref_loads() -> u64` | how often `packed-refs` was read (needs and fails nothing) |
| `bgit.render.*_text`, `bgit.render.*_json` | every answer as text and as JSON (they need nothing) |

`GitError { code, message }` has one of these codes: `Corrupt`, `Unsupported`, `Refused`, `NotFound`, `BadArgs`, `TooLarge`,
`Busy`, `Io`. A message never holds file content.

### Writing from the library

The library opens no environment and has no clock, so the caller gives both. `add`, `commit` and the local rewrites also need `bgit.System`:
`bgit.PlainSystem` does with `.Fs`. A layer of your own can be faster: `owner` gives the user and group of a file (with a wrong
one, Git only compares the file once more), and `sync` sends many files to the disk, on Linux best from many threads at once.

```blood
fn save(mut r: bgit.Repo, home: str, now: u64) -> str needs { std.sys.Fs } fails { bgit.GitError } {
    let files: Vec<str> = ["$home/.gitconfig"]
    provide { bgit.PlainSystem } {
        let _ = r.add(bgit.AddOptions { paths: ["src"], user: bgit.ident.User { home: home.clone(), files: files.clone() } })?
        let done = r.commit(bgit.CommitOptions { message: .Some("Save the sources"), now: bgit.ident.Stamp { at: now, zone: 0 }, user: bgit.ident.User { home: home.clone(), files } })?
        done.oid.hex()
    }
}
```

### Merging in memory

`merge_tree` gives the tree that Git would write, conflict markers included, and keeps the new objects in memory: `file_in`
reads them until the next merge of the same `Repo`. Two merge bases or more are merged with each other first. The
`conflict-marker-size` attribute sets the length of the markers, as in Git; without it they have 7 characters. The kinds:

`TEXT_CONFLICT`, `ADD_ADD`, `MODIFY_DELETE`, `BINARY`, `MODE`, `SYMLINK`, `SUBMODULE`, `TYPE_CHANGE`, `FILE_DIRECTORY`.

`moved` (JSON: `moved_to`) says where a version is when it could not stay at its path.

## What it refuses

- An alternate object folder outside the repository, by any way: absolute, relative, through a link or through another alternate.
- A link anywhere among the packs and loose objects. A link or a second hard link among the refs, `HEAD` and `packed-refs`.
- Any object whose SHA-1 is not its id, and any broken delta, pack, index or tree. A broken commit-graph or multi-pack-index
  counts as absent, because both only save time.
- The content of secret files (the names in `bsafe`: environment files, keys, credentials) and of files with a second hard link.
  `status` and `changed-files` name such a file. `diff` lists it under `withheld`. `show` refuses it. Unless `BGIT_LOCK_FENCE=1`, `--no-fence`
  opens the fence. Library callers can use `fence: .None`.
- A merge of two commits without a common ancestor (`refused`, exit code 3; Git ends with 128).
  `merge-tree --allow-unrelated-histories` and `merge_tree_unrelated` merge them over an empty tree.
- To write through a link: a folder of objects, refs or logs that is a link, a log with a second hard link, a path of `add` behind
  a symbolic link. A refused `add` or `commit` leaves the repository as it was.

`bsafe` does not open a name with a backslash, which is legal outside Windows. `bgit` reads such a file itself, with the same rules
for names, links and second hard links. It looks at the path again after the read, where `bsafe` pins the open file to its folder;
only a program that swaps a folder for a link and back within one read would go unseen.

Each question checks the size of a mapped pack once, before it reads it. So a pack that was cut in place between two questions is an
error. Not proved: a pack that another program shortens in place during a question can still stop the process. Git itself never
does that; it writes a new file and renames it. Loose objects and packs may have a second hard link, as a local clone makes them.

## Where it differs from Git

- `diff --check` uses default whitespace rules and seven-character conflict markers. Custom whitespace settings and marker lengths are outside this comparison.
- **Only exact staged moves and `blame` detect renames.** Edited moves stay separate in diffs. Use `status --no-renames` to list both paths. `merge-tree` matches `-X no-renames` and misses a move when
  both sides moved a file.
- **The library reads repository settings by default.** `settings` adds the
  user's `git/ignore` and `git/attributes`. Conflicts always have the `merge` style. `init`, `add`, `commit` and `rev-parse` (for
  `core.abbrev`, `core.hooksPath` and `core.warnAmbiguousRefs`) read the user's and the system's files too (`/etc/gitconfig`, or `GIT_CONFIG_SYSTEM`), with their includes.
  So do `status`, `config`, `remote`, `for-each-ref`, `ls-files` and `blame`.
- **Settings that bgit does not follow are errors, never guesses.** When the repository's own Git configuration contains
  `include.path` or `includeIf`, `bgit` fails closed (`Unsupported`, exit code 4, JSON code `unsupported`) across repository
  commands, because an included file could alter repository settings such as `core.abbrev`. With `core.excludesFile`,
  `core.attributesFile`, `core.symlinks=false`, or `diff.algorithm` set to `patience` or `minimal` (`myers`, `default` and
  `histogram` work), `status`, `diff`, `diff-stat`, `changed-files`, `merge-tree` and `show <rev>` fail with `Unsupported`
  (exit code 4); `log`, `refs`, `merge-base` and `show <rev>:<path>` do not depend on those settings and answer.
- A hunk header has Git's default function name. `diff.<driver>.xfuncname` is not read.
- These fail with `Unsupported`: SHA-256 and reftable repositories, split and sparse indexes, grafts, filter and merge drivers
  other than LFS pointers, conflict markers of more than 65,536 characters, a diff of the checkout during an unfinished merge
  (`status` works), names that are not UTF-8.
- A separate Git folder needs `core.worktree`. The Git folder and the worktree have to name each other.
- Git's untracked cache is not used. An index that `add` writes does not have one, and has version 2 or 3, also when it had
  version 4 before. The reader checks entry lengths, extended flags and padding even when Git skips the checksum.
- `add` and `commit` fail with `Unsupported` where the configuration sets `core.sharedRepository`, `core.sparseCheckout`,
  `core.safecrlf=true`, `commit.cleanup=strip`, another `i18n.commitEncoding` than UTF-8, or `commit.gpgSign` (`--no-gpg-sign`
  commits without a signature), and where `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE` and their like are set.
- `blame` prints ids as Git 2.56 and later do: one digit more than needed only when a commit without a parent is there. An older Git
  always adds it. Use `blame --legacy-width` to match that layout. The flag leaves JSON unchanged. A file of the checkout that is not committed under its name, while another tracked file is gone, may be a rename: `blame` leaves it to Git.
- `rev-parse` prints Git's `fatal:` and `warning:` lines, but not its extra `error:` line for a `^{<type>}` of the wrong type.
- `add` stages nothing when one of its paths is ignored; Git stages the others. It adds no new submodules and knows no pathspec
  magic (`:(top)`). A name with brackets that exists, such as `app/[id]/page.tsx`, is that file and no pattern.
- `commit` takes no paths, has no `-a`, and opens no editor. A second `-F` is an error; Git takes the last one. `--date` takes ISO 8601, the form of a mail
  or of `git log`, and seconds with a zone; `yesterday` is an error.
- `commit` finishes merges, but no cherry-pick and no revert. A merge begun with `--autostash` is `Unsupported`, because bgit cannot
  bring the stashed changes back. So are, without `-m` or `-F`, `commit.cleanup=scissors` and `core.commentChar=auto`; `--no-edit` works with
  both. `git rerere` does not learn the resolution. A submodule in dispute is not staged by `add`: settle it with Git.
- A name such as `A. N. Other Jr.` keeps its last dot, as in today's Git. Git 2.43 takes it away.

## Speed

Measured on an Apple M5, release build. A repository with 51,000 commits and 43,000 refs, one process for each question, the
start of the process included:

| | bgit | git 2.98 |
|---|---|---|
| `log -n 50` | 5.1 ms | 5.1 ms |
| `refs`, all | 16.8 ms | 16.8 ms |
| `merge-tree` | 3.9 ms | 4.2 ms |
| `status`, 5,000 files | 69 ms | 78 ms, or 18 ms with its untracked cache |

A repository with 1,200 files in 60 folders, the start of the process included. The medians of 60 rounds move with the load of the
disk, so the Mac columns give the range of several runs. Linux is a small virtual server.

| | bgit, Mac | git 2.98, Mac | bgit, Linux | git 2.56, Linux |
|---|---|---|---|---|
| `add`, 1 file | 2.9 to 4.4 ms | 5.8 to 6.5 ms | 4.7 ms | 3.2 ms |
| `commit`, 1 file | 3.7 to 5.5 ms | 16 to 17 ms | 5.5 ms | 8.0 ms |
| `add`, 5 files in 5 folders | 5.8 to 8.2 ms | 10 ms | 6.5 ms | 5.0 ms |
| `commit`, 5 files in 5 folders | 7.5 to 10 ms | 22 to 23 ms | 8.2 ms | 9.4 ms |

A good part of the time waits for the disk: bgit syncs the new objects, which Git leaves out unless `core.fsync` asks for it. That
is why `add` is behind Git on Linux. The peak of memory is about 4 to 5 MiB.

`init` and `rev-parse` in a small repository, a new process for each call, medians of 150 interleaved rounds. Most of the time is the
start of a process: `bgit --version` alone takes 2.6 ms on the Mac and 1.3 ms on Linux.

| | bgit, Mac | git 2.98, Mac | bgit, Linux | git 2.55, Linux |
|---|---|---|---|---|
| `init -q -b main` | 3.2 to 4.1 ms | 7.3 to 9.1 ms | 2.0 ms | 4.3 ms |
| `rev-parse HEAD` | 2.6 to 3.0 ms | 4.2 to 4.8 ms | 1.8 ms | 1.8 ms |
| `rev-parse --show-toplevel` | 2.4 to 2.7 ms | 4.1 to 4.6 ms | 1.5 ms | 1.7 ms |
| `rev-parse --abbrev-ref HEAD` | 2.5 to 2.8 ms | 4.1 to 4.7 ms | 1.6 ms | 1.7 ms |

On Linux with 8 cores, a repository with 12,000 files and 1,500 commits, and Git 2.56. The medians of 15 rounds:

| | bgit | git |
|---|---|---|
| `status` | 20 ms | 18 ms |
| `log -n 50` | 1.6 ms | 3.5 ms |
| `ls-files` | 4.1 ms | 3.5 ms |
| `config --get`, `for-each-ref`, `symbolic-ref` | 0.9 to 1.0 ms | 0.9 to 1.4 ms |

`blame -L` of 11 lines takes about as long as Git: 6 to 48 ms on the 16 most changed files of two public projects with 2,400 and 5,600
commits, with a median of 32 ms. A third of it is the check of each object against its id, which Git leaves out.

With 6,000 files, 400 commits and 300 branches on the Mac, `ls-files`, `for-each-ref`, `diff --hunk-index`, `log -S`, `--grep`, `-L` and
`--symbols`, `lane-diff`, `trial-merge` and `branch --prune-merged --dry-run` take 2 to 21 ms each. `status -sb` takes 15 to 20 ms there, as Git
does. When the index was written in the same second as the files, both have to read every file: about 0.3 s for bgit and 0.1 s for Git.

In an open `Repo`, on the fixtures of the checks: `log` of 50 commits among 50,000 packed refs about 0.1 ms, a criss-cross
`merge_tree` with three conflicts about 0.2 ms.

## The base for a `.bext` extension

`bgit.bridge.MANIFEST` and `bgit.bridge.call(name, args, options) -> Bytes` are everything except the C entry points. `args` is a JSON
list with the path of the repository first. They only read. This library exports no symbol, so the extension is a small
package of its own, with the dependency and the grant as above, `caps: [.Fs, .Scheduler]` and `ffi: Ffi { symbols: ["bext_*"] }`:

```blood
namespace bext_bgit

/// Copy what fits; the caller sees from the length that it needs a larger buffer.
fn hand(b: [u8], mut to: [u8]) -> i64 {
    if b.len() <= to.len() { for i in 0..b.len() { to[i] = b[i] } }
    b.len().to_i64()
}

@export("bext_abi_version")
pub fn bext_abi_version() -> u32 { 1 }

@export("bext_manifest")
pub fn bext_manifest(mut out: [u8]) -> i64 { hand(bgit.bridge.MANIFEST, mut out) }

@export("bext_call")
pub fn bext_call(fn_name: [u8], args_json: [u8], mut out: [u8], mut err: [u8]) -> i64 {
    provide { std.sys.SystemFs } {
        try { hand(bgit.bridge.call(bgit.util.text(fn_name), args_json, bgit.Options {})?, mut out) } catch {
            bgit.GitError { code, message } => {
                let text = "${code.slug()}: $message"
                let b: [u8] = text
                let n = std.num.min(b.len(), err.len())
                for i in 0..n { err[i] = b[i] }
                // An error is below 0, also when `err` has no room for its text: 0 would be a success.
                -(std.num.max(n, 1).to_i64())
            }
        }
    }
}
```

```sh
blood build . --release --emit cdylib --rt-prefix bext_bgit -o bext_bgit.bext.dylib
```

Its functions are `status`, `log`, `refs`, `show`, `show_file`, `diff`, `diff_stat`, `changed_files`, `merge_base` and `merge_tree`.
`bgit call log '[".","HEAD",5]'` shows an answer without an extension.

## The 36 checks

`bgit torture-check --all` makes its fixtures with stock `git` in the folder for temporary files, and asks stock `git` for the
right answers. Use stock Git 2.98.0 for the full comparison on macOS and Linux. In check 34, Git 2.55.0
can print a commit header for `show -- b` even when the commit did not change that path. Git 2.43.0 prints UTC dates differently,
accepts a numeric prefix in malformed marker sizes and can detect renames even with `-X no-renames`.
Only check 35 has a time limit: one second for a cold answer. A child that hangs for two minutes is stopped.

| | Check |
|---|---|
| 1 | Alternates outside the root are refused, and no answer shows a fenced file |
| 2 | Links among the packs and objects are refused |
| 3 | Links and hard links among the refs are refused |
| 4 | Broken deltas: rings, wrong sizes, wrong offsets, a chain of 2,000, and 400 random wrong bytes in a pack |
| 5 | The index, a pack and its index cut at hundreds of places |
| 6 | Reads while another process commits, repacks, collects and prunes |
| 7 | Objects under a wrong id |
| 8 | 50,000 packed refs, read once |
| 9 | Criss-cross merges: both merge bases, Git's trees, the conflict kinds, nothing written |
| 10 | Names in another case and untracked folders, including distinct `Lib`, `LIB` and `lib` on case-sensitive disks |
| 11 | 18 odd states, skewed dates, tied merge bases from seed 253 round 16, and random histories compared with Git |
| 12 | Unrelated histories: refused as Git refuses them, merged like Git with `--allow-unrelated-histories` |
| 13 | `conflict-marker-size`: 17 rules, valid and odd, give Git's trees |
| 14 | Changed files with a backslash in the name: Git's diffs; only fenced names and second hard links are withheld |
| 15 | `add` and `git add` in twin repositories, 40 kinds of change: the same index, status and diffs |
| 16 | 42 commit cases compare IDs, refs and logs, including file and directory prefixes and messages from `-F`. Both repositories must pass `git fsck --full --strict` |
| 17 | Random work staged and committed by both: the same ids |
| 18 | Commits in linked worktrees, also of a bare repository; the lock of one leaves the others free |
| 19 | A held `index.lock`, `HEAD.lock` or branch lock stops the write without changes. Concurrent writers preserve all 16 updates |
| 20 | Secrets are refused by name, withheld by folder and pattern, and in no object |
| 21 | 62 refusals check the exit code, the reason and that no byte changed |
| 22 | No hook, filter, editor or signer runs, each commit says so, and nothing reaches a remote |
| 23 | Times, device, inode, owner and size in the index are the ones that Git writes |
| 24 | Help, short status flags, log limits and one-line output, diff stats and names, JSON parity and error hints |
| 25 | `commit` in an unfinished `git merge`, 35 kinds and random ones, also in linked worktrees and with `-F`: Git's parents, trees, messages and logs, nothing left of the merge, and `git fsck --full --strict` on both sides |
| 26 | Telemetry on and off: the same answers and exit codes, one line for each call without a word of the user, none when it is off, and a log that cannot be written changes nothing |
| 27 | `rev-parse` in 18 folders (subfolders, worktrees, bare, detached, no commit, submodule): Git's output, messages and exit codes, also with 17,000 packed objects and with settings. `init`: every file, folder and mode as Git leaves them, again in the same place, with `git fsck --full --strict`, `add` and `commit`; eight at once; refusals change nothing |
| 28 | `config`: every scope, type, include, condition and environment as `git config`; writes and what bgit does not read are left to Git, and no file changes |
| 29 | `symbolic-ref`, `for-each-ref`, `merge-base`, `remote` and more of `rev-parse` in 11 places, also in submodules and the Git folder. External branch and fetch settings |
| 30 | `ls-files` with odd names, patterns and disputes in 12 folders; `status -z` and `--ignore-submodules` on 8 checkouts with submodules. Status headers, relative paths and staged renames |
| 31 | A checkout of 3,780 files, looked at by many threads, in random states: status and diffs as Git's |
| 32 | `blame` on random histories with renames, merges and edits that are not committed: Git's text, commits and source lines; secrets are refused. Configured mailmaps and unborn bare HEAD |
| 33 | A pack cut in place under an open repository: a clean error, and right answers once it is whole again |
| 34 | Review ids, stale commits, receipts, stacked folders, branch and worktree discovery, configuration, URLs, history, diff formats, whitespace and help |
| 35 | `ls-files`, `for-each-ref`, joined short flags, `diff` of bare paths, `log -S`, `--grep` and `-L` as Git answers; `trial-merge` as `git merge-tree`; `stash`, `amend`, `reset --soft` and `--prune-merged` in twin repositories; guards and dry runs that change nothing; pages of hunks with cursors; 13 cold answers on 6,000 files, each within a second |
| 36 | Dirty gitlink patches, line counts and status flags, staged R100 text and JSON, legacy blame widths, hunk references and read-only explanations |

`--seed` and `--rounds` make checks 11, 17, 25, 31 and 32 fuzzers. The run always removes its folders, also after a failure; the line of a failed
check says what differed, and `--only` with the same seed makes the case again. Only a run that is killed leaves its
`bgit-torture-*` folder behind.
