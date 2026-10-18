#### Changed your mind?

All commands are run inside `work/hello`.

# Add the bad comment, then discard it before staging

I change `hello.sh` to:

```bash
#!/bin/bash

# This is a bad comment. We want to revert it.
name=${1:-"World"}

echo "Hello, $name"
```

```bash
git status --short
```

```
 M hello.sh
```

The file is changed but **not staged**. To throw away the change:

```bash
git restore hello.sh
cat hello.sh
```

The file is back to the last commit.

