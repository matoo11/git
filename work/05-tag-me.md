#### TAG me

All commands are run inside `work/hello`.

A **tag** is a name for a commit, like a bookmark. It is easier to remember `v1` than `90aeb9d`.

# Tag the current version as v1

```bash
git tag v1
```

This puts the tag `v1` on the commit where I am now (the latest one).

# Tag the previous version as v1-beta (no hashes)

`v1~1` means "one commit before `v1`". So I don't need a hash.

```bash
git checkout v1~1
git tag v1-beta
```

# Move between v1 and v1-beta

```bash
git checkout v1-beta
cat hello.sh
```

```
HEAD is now at 4f5b6df Add comment
#!/bin/bash

# Default is "World"
echo "Hello, $1"
```

```bash
git checkout v1
cat hello.sh
```

```
HEAD is now at 90aeb9d Add default value for name
#!/bin/bash

# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```

Then I go back to the branch:

```bash
git switch main
```

# List all tags

```bash
git tag
```

```
v1
v1-beta
```

I can also see the tags in the log:

```bash
git log --pretty=format:"* %h %ad | %s%d [%an]" --date=short
```

```
* 90aeb9d 2026-10-18 | Add default value for name (HEAD -> main, tag: v1) [alimahdi]
* 4f5b6df 2026-10-18 | Add comment (tag: v1-beta) [alimahdi]
* 4e89244 2026-10-18 | Use first argument as name [alimahdi]
* 6ab7739 2026-10-18 | First commit [alimahdi]
```

---

## Challenges faced

- I had to tag the previous commit without using its hash.

## Solutions implemented

- I used `v1~1` ("one commit before v1").
- Another way in one command: `git tag v1-beta v1~1`.

## Lessons learned

- Tags give easy names to important commits (like versions).
- I can use a tag name anywhere I use a hash: `git checkout v1`.
- A tag does not move. A branch moves when I make new commits.
