#### Move it

All commands are run inside `work/hello`.

# Move hello.sh into lib/

```bash
mkdir lib
git mv hello.sh lib/hello.sh
git status --short
```

```
R  hello.sh -> lib/hello.sh
```

`R` means **renamed**. `git mv` moves the file and stages the move in one step.

(Same as: `mv hello.sh lib/` then `git add lib/hello.sh` then `git rm hello.sh`.)

# Commit the move

```bash
git commit -m "Moved hello.sh to lib"
```

# Create the Makefile

I make a file named `Makefile` in the root of the repo:

```makefile
TARGET="lib/hello.sh"

run:
	bash ${TARGET}
```

The line under `run:` must start with a **TAB**, not spaces.

# Commit the Makefile

```bash
git add Makefile
git commit -m "Added a Makefile"
```

Test it:

```bash
make run
```

```
bash "lib/hello.sh"
Hello, World
```

```bash
git log --oneline -3
```

```
94d1134 (HEAD -> main) Added a Makefile
9a40177 Moved hello.sh to lib
42aee32 add author
```

---

## Challenges faced

- `make` gave the error `missing separator` when the line under `run:` used spaces.

## Solutions implemented

- I used a real TAB before `bash ${TARGET}`.

## Lessons learned

- `git mv` is better than `mv`. Git sees it as a **rename**, and the move is already staged.
- A `Makefile` gives a short command (`make run`) to run the program.
