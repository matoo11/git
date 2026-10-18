#### Branching

All commands are run inside `work/hello`.

A **branch** is a separate line of work. I can change things there without touching `main`.

# Create and switch to branch greet

```bash
git switch -c greet
```

```
Switched to a new branch 'greet'
```

`-c` means "create". (Old way: `git checkout -b greet`.)

# Create lib/greeter.sh and commit

`lib/greeter.sh`:

```bash
#!/bin/bash

Greeter() {
    who="$1"
    echo "Hello, $who"
}
```

```bash
git add lib/greeter.sh
git commit -m "Added greeter function"
```

# Update lib/hello.sh, stage and commit

`lib/hello.sh`:

```bash
#!/bin/bash

source lib/greeter.sh

name="$1"
if [ -z "$name" ]; then
    name="World"
fi

Greeter "$name"
```

```bash
git add lib/hello.sh
git commit -m "Hello uses greeter"
```

# Update the Makefile comment and commit

`Makefile`:

```makefile
# Ensure it runs the updated lib/hello.sh file
TARGET="lib/hello.sh"

run:
	bash ${TARGET}
```

```bash
git add Makefile
git commit -m "Updated Makefile"
make run
```

```
bash "lib/hello.sh"
Hello, World
```

# Switch back to main

```bash
git switch main
```

# Diff main vs greet: Makefile

```bash
git diff main greet -- Makefile
```

```diff
@@ -1,3 +1,4 @@
+# Ensure it runs the updated lib/hello.sh file
 TARGET="lib/hello.sh"
```

`+` = the line is in `greet` but not in `main`.

# Diff main vs greet: lib/hello.sh

```bash
git diff main greet -- lib/hello.sh
```

```diff
 #!/bin/bash
 
-# Default is World
-# Author: Jim Weirich (jim@somewhere.com)
-name=${1:-"World"}
+source lib/greeter.sh
 
-echo "Hello, $name"
+name="$1"
+if [ -z "$name" ]; then
+    name="World"
+fi
+
+Greeter "$name"
```

`-` = the line is only in `main`. `+` = the line is only in `greet`.

# Diff main vs greet: lib/greeter.sh

```bash
git diff main greet -- lib/greeter.sh
```

```diff
new file mode 100644
+#!/bin/bash
+
+Greeter() {
+    who="$1"
+    echo "Hello, $who"
+}
```

The file is **new**. It is only in `greet`.

# Create README.md and commit

I am on `main`. `README.md`:

```
This is the Hello World example from the git project.
```

```bash
git add README.md
git commit -m "Added README"
```

# Show the commit tree of all branches

```bash
git log --oneline --graph --all --decorate
```

```
* 754049b (greet) Updated Makefile
* 84d65a4 Hello uses greeter
* 8a78bf7 Added greeter function
| * 8e87c73 (HEAD -> main) Added README
|/
* 94d1134 Added a Makefile
* 9a40177 Moved hello.sh to lib
* 42aee32 add author
* 90aeb9d (tag: v1) Add default value for name
* 4f5b6df (tag: v1-beta) Add comment
* 4e89244 Use first argument as name
* 6ab7739 First commit
```

## Commit tree diagram

```
                              8a78bf7 ── 84d65a4 ── 754049b   (greet)
                             /
6ab7739 ─ 4e89244 ─ 4f5b6df ─ 90aeb9d ─ 42aee32 ─ 9a40177 ─ 94d1134
         (v1-beta)  (v1)                                     \
                                                              8e87c73   (main)
```

Both branches start from `94d1134 Added a Makefile`. After that they **diverge** (go different ways):
- `greet` has 3 new commits (greeter).
- `main` has 1 new commit (README).

---

## Challenges faced

- After I made `README.md` on `main`, the two branches have different commits. It is hard to see this with a normal `git log`.

## Solutions implemented

- I used `git log --graph --all` to see all branches as a tree.

## Lessons learned

- `git switch -c <name>` creates a branch and moves to it.
- Commits on one branch do not change the other branch.
- `git diff branch1 branch2 -- <file>` compares one file between two branches.
