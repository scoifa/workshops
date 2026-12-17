# Find and copy a note in a Linux terminal

Use a practice folder to find a note, put a copy in a handouts folder and
check that both files have the same contents. Allow about 15 minutes. You
need a Linux terminal or WSL and an ordinary user account. Tested with
Bash and GNU coreutils on x86-64 Linux.

Run the blocks in the same shell so the folder variables stay available.

## Create and find the note

```sh
start_dir=$PWD
practice_dir=$(mktemp -d)
cd "$practice_dir"
pwd
printf '%s\n' 'bring a browser and a text editor' > 'session note.txt'
ls -1
```

`pwd` prints your current directory. It should match `practice_dir`, the
fresh folder made by `mktemp -d`. `ls -1` lists one entry per line. You
should see `session note.txt`. The `>` writes the sample line to that file.
Quotes tell the shell to treat `session note.txt` as a single path even
though it contains a space.

## Organize a copy

```sh
mkdir handouts
cp 'session note.txt' 'handouts/session note.txt'
cd handouts
pwd
ls -1
cat 'session note.txt'
cmp '../session note.txt' 'session note.txt'
```

`mkdir` creates the destination folder and `cp` copies the note. After
`cd handouts`, `pwd` ends in `/handouts`. You should see the copied note in
`ls` and read `bring a browser and a text editor` with `cat`. The `..` in
`../session note.txt` means the parent directory. `cmp` prints nothing
when the two files match.

## Clean up

Return to your starting directory and remove the two sample files, then
remove the empty practice directories. `rmdir` only removes empty folders.

```sh
cd "$start_dir"
rm -- "$practice_dir/session note.txt" "$practice_dir/handouts/session note.txt"
rmdir -- "$practice_dir/handouts" "$practice_dir"
```

## Continue

- [Read file permissions on two sample files](../linux-permissions/README.md)
  to learn who can read and edit a file.
- [Run the local web server lab](https://github.com/scoifa/infra/blob/main/docs/first-lab.md)
  when you are comfortable navigating a project in the terminal.
