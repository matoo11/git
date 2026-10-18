#### blobs, trees and commits

All commands are run inside `work/hello`.

# Explore the .git/ directory

```bash
cd .git
ls -p
```

```
branches/  COMMIT_EDITMSG  config  description  HEAD  hooks/
index  info/  logs/  objects/  ORIG_HEAD  packed-refs  refs/
```

```bash
cat HEAD
```

```
ref: refs/heads/main
```

```bash
cat config
```

```
[core]
	repositoryformatversion = 0
	filemode = true
	bare = false
	logallrefupdates = true
```

```bash
ls objects
ls refs/heads refs/tags
```

## .git/ explanation (for the audit)

| Entry | Purpose |
|-------|---------|
| `objects/` | The **database** of git. Every file (blob), folder (tree) and commit is saved here, named by its hash. The first 2 letters of the hash are the folder name. |
| `config` | Settings for **this repo only** (for example remotes and branches). |
| `refs/` | Pointers to commits. `refs/heads/` = branches, `refs/tags/` = tags, `refs/remotes/` = remote branches. Each file has one commit hash inside. |
| `HEAD` | Says **where I am now**. Usually it points to a branch (`ref: refs/heads/main`). In detached HEAD it holds a commit hash. |
| `index` | The **staging area**. What I `git add` goes here. |
| `hooks/` | Scripts that git can run on events (like before a commit). |
| `logs/` | The **reflog**: the history of where HEAD and the branches pointed. |
| `packed-refs` | Many refs (like tags) saved together in one file. |
| `COMMIT_EDITMSG` | The message of the last commit. |
| `ORIG_HEAD` | Where HEAD was before a big change (reset, merge, rebase). |

