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

