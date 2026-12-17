# Make and inspect two local Git commits

Create a checklist, save it in Git, then add a second item. You will see how
a working file, the staged change and the saved history differ. Allow about
20 minutes and use Git 2.28 or later, a POSIX-compatible shell and a writable
practice directory. Tested with Git 2.56.1 and Bash on x86-64 Linux with
networking disabled.

## Save the first version

In a folder you use for practice, choose an unused name for a new directory.
The example uses `git-checklist-lab`. Run each block in the same shell.

```sh
mkdir git-checklist-lab
cd git-checklist-lab
git init -b main
git config --local user.name 'Practice Learner'
git config --local user.email 'learner@example.invalid'
printf '%s\n' '- open the sample page' > checklist.txt
git status --short
```

`?? checklist.txt` means Git sees a new, untracked file. The name and email
you just set apply to this practice repository.

```sh
git add checklist.txt
git diff --cached -- checklist.txt
git commit -m 'add a sample review checklist'
```

The staged diff shows one added line. The commit saves that version in the
repository history.

## Stage and save a second change

```sh
printf '%s\n' '- check the link with a keyboard' >> checklist.txt
git status --short
git diff -- checklist.txt
git diff --cached -- checklist.txt
```

The status shows an unstaged modification. The first diff shows the new line.
The staged diff is empty because you have yet to stage this edit.

```sh
git add checklist.txt
git diff -- checklist.txt
git diff --cached -- checklist.txt
git commit -m 'add a keyboard check'
```

Now the unstaged diff is empty and the staged diff contains the new line.
The second commit saves the updated checklist.

## Inspect the result

```sh
git log --oneline
git show HEAD~1:checklist.txt
git diff HEAD~1 HEAD -- checklist.txt
git status --short
```

The log lists two commits, newest first. `git show` prints the checklist
from the first commit. The diff shows the line added in the second commit,
and the status prints nothing because the working tree is clean.

## Clean up and continue

Run `cd ..`. Keep the practice folder if you want to review the history
again, or remove `git-checklist-lab` with your file manager when finished.

- [Open and update a first pull request](../first-pull-request/README.md)
  to practice sharing a change for review.
- [Pro Git on recording changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)
  explains which state Git uses when you commit.
