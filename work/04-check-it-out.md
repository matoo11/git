#### Check it out

All commands are run inside `work/hello`.

First I look at the history to find the commits:

```bash
git log --oneline
```

```
90aeb9d Add default value for name
4f5b6df Add comment
4e89244 Use first argument as name
6ab7739 First commit
```

# Restore the first snapshot

The first commit is `6ab7739`.

```bash
git checkout 6ab7739
```

Git says: `You are in 'detached HEAD' state`.
This means I am looking at an old commit, not at a branch.

# Print hello.sh

```bash
cat hello.sh
```

```
echo "Hello, World"
```

# Restore the second most recent snapshot

The second most recent commit is the one before the last one.
`main~1` means "one commit before `main`".

```bash
git checkout main~1
```

```
HEAD is now at 4f5b6df Add comment
```

# Print hello.sh

```bash
cat hello.sh
```

```
#!/bin/bash

# Default is "World"
echo "Hello, $1"
```

# Return to the latest version on main (no hashes)

```bash
git switch main
```

(`git checkout main` also works.)

```bash
cat hello.sh
```

```
#!/bin/bash

# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```

---

## Challenges faced

- After `git checkout <hash>`, git showed a warning about **detached HEAD**. At first it looked like an error.

## Solutions implemented

- I learned it is not an error. It only means HEAD points to a commit, not to a branch.
- To go back, I switch to the branch name: `git switch main`.

## Lessons learned

- `git checkout <hash>` lets me travel back in time and see old files.
- `HEAD~1` / `main~1` = one commit before. `~2` = two commits before.
- I should not make new commits in detached HEAD. They are not on any branch.
