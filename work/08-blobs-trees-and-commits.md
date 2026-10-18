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

# Find the latest object hash

The latest object is the last commit. HEAD points to it:

```bash
git rev-parse HEAD
```

```
94d1134e940849167ef388c3d0b991a64bed006f
```

(Or: `git log -1 --format=%H`.)

# Print the type of the object

```bash
git cat-file -t 94d1134
```

```
commit
```

# Print the content of the object

```bash
git cat-file -p 94d1134
```

```
tree e49dbd07bee8b3af3962c6dae10ed7212dfe7b9b
parent 9a40177cca92614ef4f67187dce3867fd1ffca48
author alimahdi <aliimahdi29999911@gmail.com> 1792345071 +0300
committer alimahdi <aliimahdi29999911@gmail.com> 1792345071 +0300

Added a Makefile
```

A commit has: a **tree** (the files), a **parent** (the commit before), the author, the committer and the message.

# Dump the directory tree referenced by the commit

```bash
git cat-file -p e49dbd0
```

```
100644 blob 407082da4bc68dba41102de9599b0a7c9def931b	Makefile
040000 tree 7d9f22dcae301648c44efa62259ebf129ada2b14	lib
```

The root folder has one file (**blob**) `Makefile` and one folder (**tree**) `lib`.

(Short way: `git ls-tree HEAD`.)

# Dump the lib/ directory

```bash
git cat-file -p 7d9f22d
```

```
100644 blob 96257135251f0623fbbbf91ffd3b9796c4795a0e	hello.sh
```

# Dump the hello.sh file

```bash
git cat-file -t 9625713
git cat-file -p 9625713
```

```
blob
#!/bin/bash

# Default is World
# Author: Jim Weirich (jim@somewhere.com)
name=${1:-"World"}

echo "Hello, $name"
```

(Short way without hashes: `git cat-file -p HEAD:lib/hello.sh`.)

Summary:

```
commit 94d1134
  └── tree e49dbd0 (root)
        ├── blob 407082d  Makefile
        └── tree 7d9f22d  lib/
              └── blob 9625713  hello.sh
```

---

## Challenges faced

- The files in `.git/objects/` are compressed. I can't read them with `cat`.

## Solutions implemented

- I used `git cat-file -t` (type) and `git cat-file -p` (content) to read them.

## Lessons learned

- Git has 3 main object types: **commit**, **tree** (a folder) and **blob** (a file's content).
- A commit points to a tree. A tree points to blobs and other trees.
- Every object is named by a hash of its content. Same content = same hash.
