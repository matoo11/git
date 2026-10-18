#### Setting Up Git

# Install Git and check the version

```bash
sudo apt install git
git --version
```

Output: `git version 2.43.0`

# Configure username

```bash
git config --global user.name "alimahdi"
```

# Configure email

```bash
git config --global user.email "aliimahdi29999911@gmail.com"
```

# Verify the configuration

```bash
git config --list
```

This shows all the settings. I check that my name and email are there.

---

## Challenges faced

- No problems. Git was already on my computer.

## Solutions implemented

- I used `--global` so the name and email work in all my projects.

## Lessons learned

- Git puts my name and email on every commit.
- So I must set them before I make my first commit.
