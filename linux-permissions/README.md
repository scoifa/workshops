# Read file permissions on two sample files

Set permissions on a private note and a handout, then read their owner,
group and access bits. Allow about 15 minutes. You need a Linux shell or
WSL with GNU coreutils. Tested with Bash as an ordinary user on x86-64
Linux. If you are getting used to paths and commands, start with the
[terminal lab](../linux-terminal/README.md).

## Make the sample files

Run the blocks in the same shell.

```sh
start_dir=$PWD
practice_dir=$(mktemp -d)
cd "$practice_dir"
printf '%s\n' 'sample private reminder' > private-note.txt
printf '%s\n' 'sample workshop instructions' > handout.txt
ls -l private-note.txt handout.txt
```

Each file has a user owner and group owner. `ls -l` prints them before the
file size. The permission field starts with `-` for a regular file and
continues with three groups of three characters. The groups describe
permissions for the user owner, the owning group and everyone else. Within
each group, `r` means read, `w` means write and `x` means execute. A dash
means that bit is absent.

## Set and verify the modes

```sh
chmod 600 private-note.txt
chmod 640 handout.txt
ls -l private-note.txt handout.txt
stat -c '%a %U %G %n' private-note.txt handout.txt
```

The first digit is for the owner, the second for the group and the third
for others. Read is `4`, write is `2` and execute is `1`. A `6` combines
read and write.

| File | Expected permission field | Meaning |
| --- | --- | --- |
| `private-note.txt` | `-rw-------` | The owner can read and write. The group and others have no permission bits set. |
| `handout.txt` | `-rw-r-----` | The owner can read and write. The group has the read bit. |

`stat` should print modes `600` and `640` followed by each owner, group
and filename. `chmod` changes the permission bits while the owner and group
stay the same. Group members also need permission to traverse the parent
directories to read a file. The private `mktemp` directory in this exercise
keeps the sample files inside your account's practice area.

A service migration may need an administrator to assign a file to a
different user with `chown`. Use the learner-owned files here so the
exercise needs only `chmod` and your own account.

## Clean up

```sh
cd "$start_dir"
rm -- "$practice_dir/private-note.txt" "$practice_dir/handout.txt"
rmdir -- "$practice_dir"
```

## Continue

- Read `man ls`, `man chmod` and `man stat` for more ways to inspect and set modes.
- Try the [synthetic backup and restore drill](https://github.com/scoifa/infra/blob/main/docs/backups.md#rehearse-without-a-device),
  which also verifies permissions on restored files.
