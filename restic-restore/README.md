# Restore one restic snapshot and verify it

Back up an invented note, choose its snapshot ID and restore it to a
different directory. You will prove that the restored bytes and permissions
match the original. Allow about 20 minutes. You need Bash, restic, Python 3,
GNU file utilities and temporary local storage. Tested with restic 0.20.0
on x86-64 Linux with networking disabled.

Run the blocks in the same shell. The notes and password in this exercise
are created for one disposable repository.

## Separate the three paths

```sh
lab=$(mktemp -d)
mkdir "$lab/source" "$lab/cache"
printf '%s\n' 'synthetic project checklist' > "$lab/source/checklist.txt"
chmod 640 "$lab/source/checklist.txt"
(umask 077; head -c 24 /dev/urandom | base64 > "$lab/password")

lab_restic() {
  env -u RESTIC_REPOSITORY_FILE -u RESTIC_PASSWORD -u RESTIC_PASSWORD_COMMAND \
    restic --repo "$lab/repository" --password-file "$lab/password" \
    --cache-dir "$lab/cache" "$@"
}
```

The source is `"$lab/source"`. The temporary encrypted backup repository is
`"$lab/repository"`. Restic will restore files into `"$lab/restored"`,
away from both the source and repository.

## Save and select one snapshot

```sh
lab_restic init
(cd "$lab"; lab_restic backup source)
lab_restic snapshots
snapshot=$(lab_restic snapshots --json | python3 -c 'import json, sys; [only] = json.load(sys.stdin); print(only["id"])')
printf 'snapshot %s\n' "$snapshot"
```

The snapshot list shows one entry. The command records its full ID for
restoration. The short ID shown in the table is the beginning of the same ID.

## Restore and prove the result

```sh
lab_restic restore "$snapshot" --target "$lab/restored"
cmp "$lab/source/checklist.txt" "$lab/restored/source/checklist.txt"
stat -c '%a %n' "$lab/restored/source/checklist.txt"
```

`cmp` prints nothing when the bytes match. The mode printed by `stat`
should be `640`. Record the snapshot ID, successful comparison and mode
for this synthetic task. A repository check can verify stored data but
the restore check shows whether the selected snapshot yields the file and
mode you expected in a separate destination.

## Clean up

Confirm that `printf '%s\n' "$lab"` points to the temporary folder created
for this exercise. Remove that folder when you no longer need the sample.

```sh
test -n "${lab:-}" && rm -r -- "$lab"
unset lab snapshot
unset -f lab_restic
```

- [Restic restore documentation](https://restic.readthedocs.io/en/stable/050_restore.html)
- [SCOIFA backup and restore guide](https://github.com/scoifa/infra/blob/main/docs/backups.md#rehearse-without-a-device)
