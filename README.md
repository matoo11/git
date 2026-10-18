# Git Project

Learning version control with Git, from first commits to bare repositories.

## Structure

```
.
├── README.md        # this file
├── task.md          # checklist of every task
└── work/
    ├── 01-setting-up-git.md
    ├── 02-git-commits-to-commit.md
    ├── 03-history.md
    ├── 04-check-it-out.md
    ├── 05-tag-me.md
    ├── 06-changed-your-mind.md
    ├── 07-move-it.md
    ├── 08-blobs-trees-and-commits.md
    ├── 09-branching.md
    ├── 10-conflicts-merging-and-rebasing.md
    ├── 11-local-and-remote-repositories.md
    ├── 12-bare-repositories.md
    ├── hello/           # exercise repo (created in task 2)
    ├── cloned_hello/    # clone (created in task 11)
    ├── remote_hello.git/ # extra remote (created in task 11)
    └── hello.git/       # bare repo (created in task 12)
```

Each `work/NN-*.md` file holds the commands run for that task, followed by challenges faced, solutions implemented and lessons learned.

## Running the program

```bash
cd work/hello
make run
```
