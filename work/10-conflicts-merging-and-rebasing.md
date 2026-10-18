#### Conflicts, merging and rebasing

All commands are run inside `work/hello`.

# Merge main into greet branch

`main` has a new commit (README) that `greet` does not have. I bring it into `greet`:

```bash
git switch greet
git merge main
```

```
Merge made by the 'ort' strategy.
 README.md | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

```bash
git log --oneline --graph --all
```

```
*   c6b98d8 Merge branch 'main' into greet
|\
| * 8e87c73 Added README
* | 754049b Updated Makefile
* | 84d65a4 Hello uses greeter
* | 8a78bf7 Added greeter function
|/
* 94d1134 Added a Makefile
```

Git made a **merge commit** (`c6b98d8`). It has 2 parents.

# Switch to main branch and make changes to hello.sh file

```bash
git switch main
```

`lib/hello.sh`:

```bash
#!/bin/bash

echo "What's your name"
read my_name

echo "Hello, $my_name"
```

```bash
git add lib/hello.sh
git commit -m "Updated hello.sh to read name"
```

# Merging main into greet branch (conflict)

```bash
git switch greet
git merge main
```

```
Auto-merging lib/hello.sh
CONFLICT (content): Merge conflict in lib/hello.sh
Automatic merge failed; fix conflicts and then commit the result.
```

Both branches changed the **same lines** of `lib/hello.sh`. Git can't choose, so it asks me.

```bash
cat lib/hello.sh
```

```
#!/bin/bash

<<<<<<< HEAD
source lib/greeter.sh

name="$1"
if [ -z "$name" ]; then
    name="World"
fi

Greeter "$name"
=======
echo "What's your name"
read my_name

echo "Hello, $my_name"
>>>>>>> main
```

- Between `<<<<<<< HEAD` and `=======`: the version from `greet` (where I am).
- Between `=======` and `>>>>>>> main`: the version from `main`.

# Resolve the conflict (accept changes from main)

The task says: accept the changes from `main`.
When I merge `main` into `greet`, `main` is **"theirs"**:

```bash
git checkout --theirs lib/hello.sh
cat lib/hello.sh
```

```
#!/bin/bash

echo "What's your name"
read my_name

echo "Hello, $my_name"
```

(I could also open the file, delete the `greet` part and the `<<<<<<<`, `=======`, `>>>>>>>` lines by hand.)

# After resolving, stage the changes and commit

```bash
git add lib/hello.sh
git commit --no-edit
```

```bash
git log --oneline --graph --all
```

```
*   35fcc71 Merge branch 'main' into greet
|\
| * 583c186 Updated hello.sh to read name
* | c6b98d8 Merge branch 'main' into greet
|\|
| * 8e87c73 Added README
* | 754049b Updated Makefile
* | 84d65a4 Hello uses greeter
* | 8a78bf7 Added greeter function
|/
* 94d1134 Added a Makefile
```

# Go back to the point before the initial merge

Before the first merge, `greet` was at `754049b Updated Makefile`:

```bash
git switch greet
git reset --hard 754049b
```

```
HEAD is now at 754049b Updated Makefile
```

```
* 583c186 (main) Updated hello.sh to read name
* 8e87c73 Added README
| * 754049b (HEAD -> greet) Updated Makefile
| * 84d65a4 Hello uses greeter
| * 8a78bf7 Added greeter function
|/
* 94d1134 Added a Makefile
```

The 2 merge commits are gone from `greet`.

# Rebasing greet branch onto main

```bash
git rebase main
```

Rebase takes the `greet` commits and puts them again **on top of** `main`, one by one.

The same conflict comes again in `lib/hello.sh`:

```
CONFLICT (content): Merge conflict in lib/hello.sh
error: could not apply 84d65a4... Hello uses greeter
```

I accept `main` again. **In a rebase, `main` is "ours"** (it is the base):

```bash
git checkout --ours lib/hello.sh
git add lib/hello.sh
git rebase --continue
```

```
Successfully rebased and updated refs/heads/greet.
```

```
* b4ae8ba (HEAD -> greet) Updated Makefile
* c68449b Added greeter function
* 583c186 (main) Updated hello.sh to read name
* 8e87c73 Added README
* 94d1134 Added a Makefile
```

The history is a **straight line** now. No merge commits.

Note: the commit `Hello uses greeter` is gone. I kept `main`'s version of `hello.sh`, so this commit had no changes left, and git dropped it.

# Merging greet into main

```bash
git switch main
git merge greet
```

```
Updating 583c186..b4ae8ba
Fast-forward
 Makefile       | 1 +
 lib/greeter.sh | 6 ++++++
```

```
* b4ae8ba (HEAD -> main, greet) Updated Makefile
* c68449b Added greeter function
* 583c186 Updated hello.sh to read name
* 8e87c73 Added README
```

Test:

```bash
make run
```

```
What's your name
Ali
Hello, Ali
```

