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
