#### Git commits to commit

# Create the hello directory and hello.sh (echo "Hello, World")

```bash
mkdir hello
cd hello
echo 'echo "Hello, World"' > hello.sh
```

# Initialize the git repository in hello/

```bash
git init
```

This makes a new empty git repo inside `hello/`.

# Check the status and act accordingly (stage + commit)

```bash
git status
```

Git says `hello.sh` is **untracked**. This means git does not watch it yet.
So I add it and commit it:

```bash
git add hello.sh
git commit -m "First commit"
```

# Change hello.sh to use $1

I open `hello.sh` and change it to:

```bash
#!/bin/bash

echo "Hello, $1"
```

`$1` is the first word I give to the script. Example: `bash hello.sh Ali` prints `Hello, Ali`.

# Stage the changed file and commit (working tree clean)

```bash
git add hello.sh
git commit -m "Use first argument as name"
git status
```

Output: `nothing to commit, working tree clean`. This means everything is saved.

# Modify hello.sh with the comment and default name, then stage it

I change `hello.sh` to:

```bash
#!/bin/bash

# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```

```bash
git add hello.sh
git status
```

Output: `M  hello.sh`. The file is changed and staged.

But the task wants **two** commits, not one. So I unstage the file first:

```bash
git restore --staged hello.sh
```

# First commit: the comment on line 3

I keep only the new comment (line 3) in the file:

```bash
#!/bin/bash

# Default is "World"
echo "Hello, $1"
```

```bash
git add hello.sh
git commit -m "Add comment"
```

# Second commit: changes on lines 4 and 5

Now I add lines 4 and 5:

```bash
#!/bin/bash

# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```

```bash
git add hello.sh
git commit -m "Add default value for name"
git status
```

Test it:

```bash
bash hello.sh        # Hello, World
bash hello.sh Ali    # Hello, Ali
```

Result:

```
$ git log --oneline
90aeb9d Add default value for name
4f5b6df Add comment
4e89244 Use first argument as name
6ab7739 First commit
```

---

## Challenges faced

- The task wants the comment and the code in **two different commits**, but I already staged everything together.

## Solutions implemented

- I unstaged the file with `git restore --staged hello.sh`.
- Then I added the changes in two parts: first the comment, then the code.
- Another way is `git add -p`. It lets you choose which parts of a file to stage.

## Lessons learned

- `git status` tells me what to do next (untracked, modified, staged, or clean).
- Staging (`git add`) lets me choose what goes into the next commit.
- Small commits with one idea each make the history easy to read.
