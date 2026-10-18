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

```bash
<Write the command here>
```

# Stage the changed file and commit (working tree clean)

```bash
<Write the command here>
```

# Modify hello.sh with the comment and default name, then stage it

```bash
<Write the command here>
```

# First commit: the comment on line 3

```bash
<Write the command here>
```

# Second commit: changes on lines 4 and 5

```bash
<Write the command here>
```


---

## Challenges faced

-

## Solutions implemented

-

## Lessons learned

-
