# Try one tool in a pinned Nix shell

Enter a temporary shell, run one tool from a pinned Nixpkgs revision and
check which version you received. Allow about 10 minutes. You need Nix
with `nix-command` and flakes enabled, Bash, and either network access or
the referenced inputs already cached. Tested on x86-64 Linux with Nix
2.20.6 through Nix Portable.

A Nix shell adds selected executables to the child shell's `PATH`. A
system rebuild evaluates and activates a machine configuration. This
exercise uses the temporary shell and leaves the system configuration
alone.

## Enter the shell

```sh
nix shell 'github:NixOS/nixpkgs/66c57d8321982360dbdfea29dc7815778ae28b97#hello' \
  --command bash --noprofile --norc
```

The full commit identifies the Nixpkgs revision. It matches the
[recorded infrastructure pin](https://github.com/scoifa/infra/blob/1d6590aae99d875e16a8a68540ae2d64707c6686/flake.lock)
used when writing this lesson. On an uncached machine, Nix may download
the source and the package closure for
your platform, or build a missing package locally. Cached files may stay
in the Nix store after the exercise.

## Check what is active

Inside the temporary shell, run these commands.

```sh
command -v hello
hello --version
hello
```

The path should end in `/bin/hello` under `/nix/store/`. The tested
version was GNU Hello 2.12.3 and the command printed `Hello, world!`.
In the path, the store hash identifies the package output selected for
your platform.

Run `exit` to return to your previous shell. Run `command -v hello`
again if you want to compare the path in the two environments. The
downloaded cache needs no special cleanup for this lesson.

- [Nix shell reference](https://nix.dev/manual/nix/2.18/command-ref/new-cli/nix3-shell)
- [SCOIFA infrastructure contribution guide](https://github.com/scoifa/infra/blob/main/docs/contributing.md)
