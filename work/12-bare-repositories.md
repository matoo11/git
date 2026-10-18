#### Bare repositories

## What is a bare repository and why is it needed?

A **bare repository** is a git repo **without a working folder**. It has only the git data (the content of `.git/`): objects, refs, config and HEAD. You can't see or edit the files in it.

Why it is needed:
- It is used as a **shared / central** repo. Everyone pushes to it and pulls from it (like GitHub or Gitea on a server).
- Nobody works inside it, so a push can never break someone's open files.
- Git does not let you push to a branch that is checked out in a normal repo. A bare repo has no checked-out branch, so pushing is always safe.

By convention, the name of a bare repo ends with `.git`.

# Create bare repo hello.git from hello

I am in `work/`:

```bash
git clone --bare hello hello.git
ls hello.git
```

```
branches  config  description  HEAD  hooks  info  objects  packed-refs  refs
```

These are the same things that are inside `.git/` in a normal repo. There is no `lib/`, no `README.md`.

# Add hello.git as a remote to hello

```bash
cd hello
git remote add shared ../hello.git
git remote -v
```

```
shared	../hello.git (fetch)
shared	../hello.git (push)
```

# Update README.md in the original repo

`README.md`:

```
This is the Hello World example from the git project.
(Changed in the original and pushed to shared)
```

# Commit and push to the shared repo

```bash
git add README.md
git commit -m "Added shared comment to readme"
git push shared main
```

```
To ../hello.git
   c92e780..3fb93f0  main -> main
```

# In cloned_hello: pull the changes from shared

`cloned_hello` does not know `shared` yet, so I add it first:

```bash
cd ../cloned_hello
git remote add shared ../hello.git
git switch main
git pull shared main
```

```
From ../hello
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> shared/main
Updating c92e780..3fb93f0
Fast-forward
 README.md | 2 +-
```

```bash
cat README.md
git log --oneline -2
```

```
This is the Hello World example from the git project.
(Changed in the original and pushed to shared)

3fb93f0 Added shared comment to readme
c92e780 Changed README in original
```

The change went: `hello` → push → `hello.git` → pull → `cloned_hello`.

```
hello  ──push──►  hello.git (bare, shared)  ──pull──►  cloned_hello
```

---

## Challenges faced

- `cloned_hello` was cloned from `hello`, not from `hello.git`. So it did not have the `shared` remote.

## Solutions implemented

- I added the remote in `cloned_hello` too: `git remote add shared ../hello.git`.

## Lessons learned

- `git clone --bare` makes a repo with only the git data, no working files.
- A bare repo is the right kind of repo to push to. Servers like Gitea keep bare repos.
- A repo can have many remotes (`origin`, `shared`, ...). I choose one when I push or pull.
