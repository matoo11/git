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

