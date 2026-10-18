#### Changed your mind?

All commands are run inside `work/hello`.

# Add the bad comment, then discard it before staging

I change `hello.sh` to:

```bash
#!/bin/bash

# This is a bad comment. We want to revert it.
name=${1:-"World"}

echo "Hello, $name"
```

```bash
git status --short
```

```
 M hello.sh
```

The file is changed but **not staged**. To throw away the change:

```bash
git restore hello.sh
cat hello.sh
```

The file is back to the last commit.

# Add the unwanted comment, stage it

I change `hello.sh` to:

```bash
#!/bin/bash

# This is an unwanted but staged comment
name=${1:-"World"}

echo "Hello, $name"
```

```bash
git add hello.sh
git status --short
```

```
M  hello.sh
```

Now the change is **staged**.

# Clean the staging area and discard the changes

```bash
git restore --staged hello.sh   # 1. take it out of the staging area
git restore hello.sh            # 2. throw away the change in the file
git status
```

```
nothing to commit, working tree clean
```

(Old way: `git reset HEAD hello.sh` and `git checkout hello.sh`.)

# Add the unwanted change, stage and commit it

I change `hello.sh` to:

```bash
#!/bin/bash

# This is an unwanted but committed change
name=${1:-"World"}

echo "Hello, $name"
```

```bash
git add hello.sh
git commit -m "unwanted comment"
```

# Revert the committed change

```bash
git revert HEAD --no-edit
```

`git revert` makes a **new commit** that does the opposite of the last commit.
The bad commit stays in the history, but its change is gone.

```bash
git log --oneline
```

```
c4b32f4 Revert "unwanted comment"
22f653d unwanted comment
90aeb9d Add default value for name
...
```

# Tag the latest commit as oops

```bash
git tag oops
```

# Remove commits after v1 (HEAD points to v1)

```bash
git reset --hard v1
```

```
HEAD is now at 90aeb9d Add default value for name
```

`reset --hard` moves the branch back to `v1` and changes the files to match it.
The 2 commits after `v1` are no longer on `main`.

```bash
git log --oneline --decorate
```

```
90aeb9d (HEAD -> main, tag: v1) Add default value for name
4f5b6df (tag: v1-beta) Add comment
4e89244 Use first argument as name
6ab7739 First commit
```

# Show logs including the deleted commits (oops)

The commits are not really gone. The tag `oops` still points to them.
`--all` shows commits from all branches **and tags**:

```bash
git log --oneline --decorate --all
```

```
c4b32f4 (tag: oops) Revert "unwanted comment"
22f653d unwanted comment
90aeb9d (HEAD -> main, tag: v1) Add default value for name
4f5b6df (tag: v1-beta) Add comment
4e89244 Use first argument as name
6ab7739 First commit
```

# Clean unreferenced commits (no logs for deleted commits)

```bash
git tag -d oops                      # 1. remove the tag (nothing points to the commits now)
git reflog expire --expire=now --all # 2. clear the reflog (git's own history of HEAD)
git gc --prune=now                   # 3. delete objects that nothing points to
```

Check:

```bash
git log --oneline --decorate --all
```

```
90aeb9d (HEAD -> main, tag: v1) Add default value for name
4f5b6df (tag: v1-beta) Add comment
4e89244 Use first argument as name
6ab7739 First commit
```

```bash
git cat-file -t c4b32f4
```

```
fatal: Not a valid object name c4b32f4
```

The deleted commits are really gone now.

# Add the author comment and commit

I change `hello.sh` to:

```bash
#!/bin/bash

# Default is World
# Author: Jim Weirich
name=${1:-"World"}

echo "Hello, $name"
```

```bash
git add hello.sh
git commit -m "add author"
```

# Add the author email and amend the last commit

I forgot the email. I change line 4:

```bash
# Author: Jim Weirich (jim@somewhere.com)
```

```bash
git add hello.sh
git commit --amend --no-edit
```

`--amend` puts the change into the **last commit**. No new commit is made.
`--no-edit` keeps the same message.

```bash
git log --oneline --decorate
```

```
42aee32 (HEAD -> main) add author
90aeb9d (tag: v1) Add default value for name
4f5b6df (tag: v1-beta) Add comment
4e89244 Use first argument as name
6ab7739 First commit
```

There is still only one "add author" commit.

---

## Challenges faced

- After `git reset --hard v1`, the commits were hidden but **not deleted**. `git log --all` still showed them because of the `oops` tag.
- Even after deleting the tag, git keeps old commits for some time (in the reflog).

## Solutions implemented

- I deleted the tag, cleared the reflog, and ran `git gc --prune=now`. Then the commits were really gone.

## Lessons learned

| Situation | Command |
|-----------|---------|
| Change not staged | `git restore <file>` |
| Change staged | `git restore --staged <file>` then `git restore <file>` |
| Change committed (keep history) | `git revert HEAD` |
| Change committed (remove it) | `git reset --hard <commit>` |
| Fix the last commit | `git commit --amend` |

- `revert` is safe for shared work, because it does not change the history.
- `reset --hard` and `--amend` change the history. Use them only on commits that are not pushed.
