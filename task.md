# Git Project — Task Checklist

Each section has its own file in [work/](work/). Write the commands you actually ran there, plus challenges and lessons learned.

> The exercises themselves are done in `work/hello/` (its own git repository). The auditor checks that repo's commit history.

## 1. Setting Up Git — [01-setting-up-git.md](work/01-setting-up-git.md)
- [x] Install Git
- [x] Configure username and email

## 2. Git commits to commit — [02-git-commits-to-commit.md](work/02-git-commits-to-commit.md)
- [x] Create `work/hello/hello.sh` with `echo "Hello, World"`
- [x] `git init` inside `hello/`
- [x] Check status, act on it (stage + commit)
- [x] Change to `#!/bin/bash` + `echo "Hello, $1"`, stage, commit (clean tree)
- [x] Add comment + default name version, stage it
- [x] Commit 1: comment on line 3 only
- [x] Commit 2: lines 4 and 5

## 3. History — [03-history.md](work/03-history.md)
- [x] Show history
- [x] One-line history
- [x] Last 2 entries
- [x] Commits from the last 5 minutes
- [x] Custom format: `* e4e3645 2023-06-10 | Added a comment (HEAD -> main) [John Doe]`

## 4. Check it out — [04-check-it-out.md](work/04-check-it-out.md)
- [x] Restore first snapshot, print `hello.sh`
- [x] Restore second most recent snapshot, print `hello.sh`
- [x] Return to latest on `main` (no hashes)

## 5. TAG me — [05-tag-me.md](work/05-tag-me.md)
- [x] Tag current version `v1`
- [x] Tag previous version `v1-beta` (no hashes)
- [x] Move between `v1` and `v1-beta`
- [x] List tags

## 6. Changed your mind? — [06-changed-your-mind.md](work/06-changed-your-mind.md)
- [x] Bad comment → discard before staging
- [x] Unwanted staged comment → unstage and discard
- [x] Unwanted committed change → revert commit
- [x] Tag latest commit `oops`, reset back to `v1`
- [x] Show logs including deleted commits (`oops`)
- [x] Remove unreferenced commits (no logs left for them)
- [x] Add author comment, commit
- [x] Add author email, amend last commit (no new commit)

## 7. Move it — [07-move-it.md](work/07-move-it.md)
- [x] `git mv` `hello.sh` → `lib/hello.sh`, commit
- [x] Create `Makefile`, commit

## 8. Blobs, trees and commits — [08-blobs-trees-and-commits.md](work/08-blobs-trees-and-commits.md)
- [x] Explore `.git/` — explain `objects/`, `config`, `refs/`, `HEAD`
- [x] Find latest object hash, print its type and content
- [x] Dump the tree of the commit
- [x] Dump `lib/` and `hello.sh`

## 9. Branching — [09-branching.md](work/09-branching.md)
- [x] Create + switch to `greet`
- [x] Add `lib/greeter.sh`, commit
- [x] Update `lib/hello.sh`, commit
- [x] Update `Makefile` comment, commit
- [x] Back on `main`: diff `Makefile`, `hello.sh`, `greeter.sh` vs `greet`
- [x] Add `README.md` on `main`, commit
- [x] Draw commit tree diagram

## 10. Conflicts, merging and rebasing — [10-conflicts-merging-and-rebasing.md](work/10-conflicts-merging-and-rebasing.md)
- [x] Merge `main` into `greet`
- [x] On `main`: change `lib/hello.sh` (read name), commit
- [x] Merge `main` into `greet` → conflict
- [x] Resolve accepting `main`, commit
- [x] Reset `greet` to before the first merge
- [x] Rebase `greet` onto `main`
- [x] Merge `greet` into `main`
- [x] Explain fast-forward and merge vs rebase

## 11. Local and remote repositories — [11-local-and-remote-repositories.md](work/11-local-and-remote-repositories.md)
- [x] Clone `hello` → `work/cloned_hello`
- [x] Show clone logs
- [x] Show remote name + details
- [x] List local and remote branches
- [x] Update `README.md` in original, commit
- [x] In clone: fetch, show logs (includes new commit)
- [x] Merge `origin/main` into local `main`
- [x] Local `greet` tracking `origin/greet`
- [x] Add a remote, push `main` and `greet`
- [x] Audit answer: single command for fetch + merge

## 12. Bare repositories — [12-bare-repositories.md](work/12-bare-repositories.md)
- [x] Explain what a bare repo is and why it's needed
- [x] Create bare `hello.git` from `hello`
- [x] Add `hello.git` as remote `shared` to `hello`
- [x] Update `README.md`, commit, push to shared
- [ ] In `cloned_hello`: pull from shared

## Submission
- [ ] Documentation complete in all `work/*.md` files
- [ ] Push to the Gitea link
