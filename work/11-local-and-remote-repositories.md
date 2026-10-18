#### Local and remote repositories

# Clone hello as cloned_hello (no copy command)

I am in the `work/` folder:

```bash
cd work
git clone hello cloned_hello
```

```
Cloning into 'cloned_hello'...
done.
```

`git clone` makes a full copy of the repo, with all the history. It also remembers where it came from (the **remote**).

# Show the logs of the clone

```bash
cd cloned_hello
git log --oneline --graph --all --decorate
```

```
* b4ae8ba (HEAD -> main, origin/main, origin/greet, origin/HEAD) Updated Makefile
* c68449b Added greeter function
* 583c186 Updated hello.sh to read name
* 8e87c73 Added README
* 94d1134 Added a Makefile
...
```

It has the same commits as `hello`.

# Show the remote name and details

```bash
git remote
```

```
origin
```

`origin` is the default name git gives to the repo I cloned from.

```bash
git remote -v
git remote show origin
```

```
* remote origin
  Fetch URL: /home/matooqy/Downloads/git/work/hello
  Push  URL: /home/matooqy/Downloads/git/work/hello
  HEAD branch: main
  Remote branches:
    greet tracked
    main  tracked
  Local branch configured for 'git pull':
    main merges with remote main
  Local ref configured for 'git push':
    main pushes to main (up to date)
```

# List all remote and local branches

```bash
git branch -a
```

```
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/greet
  remotes/origin/main
```

- `main` is a **local** branch.
- `remotes/origin/...` are **remote** branches (copies of the branches in `hello`).
- There is no local `greet` yet.

(`git branch` = local only, `git branch -r` = remote only, `git branch -a` = all.)

# Update README.md in the original repo and commit

In `work/hello`, `README.md`:

```
This is the Hello World example from the git project.
(changed in the original)
```

```bash
cd ../hello
git add README.md
git commit -m "Changed README in original"
```

# In cloned_hello: fetch and show logs

```bash
cd ../cloned_hello
git fetch
```

```
From /home/matooqy/Downloads/git/work/hello
   b4ae8ba..c92e780  main       -> origin/main
```

```bash
git log --oneline --all --decorate
```

```
c92e780 (origin/main, origin/HEAD) Changed README in original
b4ae8ba (HEAD -> main, origin/greet) Updated Makefile
c68449b Added greeter function
...
```

The new commit is in `origin/main`, but my local `main` did **not** move.
`git fetch` only downloads. It does not change my files:

```bash
cat README.md
```

```
This is the Hello World example from the git project.
```

# Merge origin/main into local main

```bash
git merge origin/main
```

```
Updating b4ae8ba..c92e780
Fast-forward
 README.md | 1 +
```

```bash
cat README.md
```

```
This is the Hello World example from the git project.
(changed in the original)
```

Now my local `main` has the change.

# Add local branch greet tracking origin/greet

```bash
git branch --track greet origin/greet
git branch -vv
```

```
  greet b4ae8ba [origin/greet] Updated Makefile
* main  c92e780 [origin/main] Changed README in original
```

`[origin/greet]` shows that local `greet` **tracks** the remote `greet`.

# Add a remote and push main and greet

I make a new empty repo to use as a remote, and add it with the name `backup`:

```bash
git init --bare ../remote_hello.git
git remote add backup ../remote_hello.git
git push backup main greet
```

```
To ../remote_hello.git
 * [new branch]      main -> main
 * [new branch]      greet -> greet
```

Check:

```bash
git remote -v
git ls-remote backup
```

```
backup	../remote_hello.git (fetch)
backup	../remote_hello.git (push)
origin	/home/matooqy/Downloads/git/work/hello (fetch)
origin	/home/matooqy/Downloads/git/work/hello (push)

b4ae8ba91d5ed852e4877ab30035ec1b2c993bd5	refs/heads/greet
c92e7806fb13018e0281467ad305e9421d1ddd43	refs/heads/main
```

## Audit question

> What is the single git command equivalent to fetch + merge?

```bash
git pull
```

`git pull` = `git fetch` + `git merge origin/main` (for the current branch).

---

## Challenges faced

- After `git fetch`, `README.md` did not change. I thought fetch did not work.
- Pushing to a normal (non-bare) repo can fail if that branch is checked out there.

## Solutions implemented

- `git fetch` only downloads to `origin/main`. I needed `git merge origin/main` to update my branch.
- For the new remote I used a **bare** repo, so pushing is safe.

## Lessons learned

- `origin` = the repo I cloned from.
- `origin/main` = my copy of `main` from the remote. It moves only on `fetch` / `pull`.
- `git fetch` = download only. `git pull` = download + merge.
- `git branch --track` links a local branch to a remote branch.
