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

