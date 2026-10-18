#### History

All commands are run inside `work/hello`.

# Show the history

```bash
git log
```

This shows every commit with the full hash, author, date and message.

```
commit 90aeb9dd1968af5e01ff6e5ddde0056689995c1d
Author: alimahdi <aliimahdi29999911@gmail.com>
Date:   Sun Oct 18 20:06:48 2026 +0300

    Add default value for name
...
```

# One-line history

```bash
git log --oneline
```

One line for each commit: the short hash and the message.

```
90aeb9d Add default value for name
4f5b6df Add comment
4e89244 Use first argument as name
6ab7739 First commit
```

# Controlled entries: last 2 entries

```bash
git log --oneline -2
```

`-2` means "show only the last 2 commits".

```
90aeb9d Add default value for name
4f5b6df Add comment
```

# Controlled entries: commits within the last 5 minutes

```bash
git log --oneline --since="5 minutes ago"
```

This shows only the commits made in the last 5 minutes.
If there are no new commits, it shows nothing.

You can also use `--until`, and other times like `"2 hours ago"` or `"yesterday"`.

# Personalized format (* e4e3645 2023-06-10 | Added a comment (HEAD -> main) [John Doe])

```bash
git log --pretty=format:"* %h %ad | %s%d [%an]" --date=short
```

```
* 90aeb9d 2026-10-18 | Add default value for name (HEAD -> main) [alimahdi]
* 4f5b6df 2026-10-18 | Add comment [alimahdi]
* 4e89244 2026-10-18 | Use first argument as name [alimahdi]
* 6ab7739 2026-10-18 | First commit [alimahdi]
```

What each part means:

| Code | Meaning |
|------|---------|
| `%h` | short commit hash |
| `%ad` | date of the commit |
| `%s` | commit message |
| `%d` | branch and tag names (like `HEAD -> main`) |
| `%an` | author name |
| `--date=short` | date as `YYYY-MM-DD` |

---

## Challenges faced

- The personalized format needs many special codes (`%h`, `%ad` ...). They are hard to remember.

## Solutions implemented

- I read `git help log` (the "PRETTY FORMATS" part) to find each code.
- Tip: you can save it as an alias so you don't type it every time:

```bash
git config --global alias.hist 'log --pretty=format:"* %h %ad | %s%d [%an]" --date=short'
git hist
```

## Lessons learned

- `git log` has many options to show only what I need.
- `--oneline` is the fastest way to see the history.
- `-N`, `--since` and `--until` limit how many commits I see.
