#### Bare repositories

## What is a bare repository and why is it needed?

A **bare repository** is a git repo **without a working folder**. It has only the git data (the content of `.git/`): objects, refs, config and HEAD. You can't see or edit the files in it.

Why it is needed:
- It is used as a **shared / central** repo. Everyone pushes to it and pulls from it (like GitHub or Gitea on a server).
- Nobody works inside it, so a push can never break someone's open files.
- Git does not let you push to a branch that is checked out in a normal repo. A bare repo has no checked-out branch, so pushing is always safe.

By convention, the name of a bare repo ends with `.git`.

