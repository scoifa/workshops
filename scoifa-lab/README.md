# Operate a service in SCOIFA Lab

In this workshop you’ll start a disposable NixOS VM, diagnose a web service
outage and verify a configuration change. The [SCOIFA Lab runbook][lab]
provides the setup, build, recovery and cleanup commands.

## What you’ll learn

- Find the pinned inputs and explain how the host checkout defines the guest.
- Check a running service and diagnose a failed health check with systemd.
- Change one setting, test a separate build and return to the original build.
- Prepare a small pull request with evidence another contributor can repeat.

## Before you begin

- Use an x86-64 Linux environment with Git, Nix and flakes enabled. See the
  [runbook][lab] for disk space, virtualization and WSL 2 guidance. Keep the
  checkout on the Linux filesystem when using WSL.
- Use a fresh, learner-owned checkout of [`scoifa/infra`][infra]. You need a
  network connection for the initial checkout and any uncached Nix downloads.
  The VM runs without a network card and serves synthetic projects on guest
  loopback. This exercise requires no SCOIFA hardware or accounts.
- On the **host**, check `uname -m`, `git --version` and `nix --version`.
  Expect `x86_64` and version output from both tools. Choose a location
  without an existing `scoifa-infra` checkout:

  ```sh
  git clone https://github.com/scoifa/infra.git scoifa-infra
  cd scoifa-infra
  git status --short
  git rev-parse --short HEAD
  ```

  Start with a clean checkout and record the revision in your notes.

The VM exercise was tested from a fresh checkout on x86-64 Ubuntu 22.04
under WSL 2 with Nix 2.35.6 and cached flake inputs.

| Place | What it contains |
| --- | --- |
| Host checkout | `flake.lock` pins inputs. `flake.nix` selects the [shared defaults][common] and the [lab guest configuration][guest]. |
| Host build output | A result link points to an immutable guest build. Keep the baseline link while testing the change. |
| Guest console | The disposable VM where you inspect Caddy, observe CPU count and run the recovery exercise. |

## 1. Predict and check the baseline

Find the CPU setting in the [guest configuration][guest] and the Caddy
listen address in the guest’s imported service configuration. Write down
how many CPUs `nproc` should report and which address `ss` should show.

Follow the [runbook][lab] to build and launch the baseline with the named
output link. In the **guest**, run `lab-health`, `lab-resources`, `nproc`
and `ss -ltn 'sport = :8080'`. Expect a healthy service, two CPUs and a
listener at `127.0.0.1:8080`. Compare your notes with the output. Explain
why the host’s own loopback address belongs to a different network stack.

## 2. Diagnose and recover

In the **guest**, follow the runbook’s controlled Caddy outage procedure.
Before restarting anything, compare these observations with the baseline:

| Check | During the outage | After recovery |
| --- | --- | --- |
| Caddy unit | Inactive after you stop it. | Active. |
| Listener | No listener on port 8080. | Listening on `127.0.0.1:8080`. |
| One-shot health unit | Failed, with a nonzero exit status. | The last run reports `Result=success`. |
| `lab-health` | Exits unsuccessfully. | Succeeds. |

Read the failed health unit’s journal output and note one line that links
the health failure to the missing listener. Restore Caddy, rerun the health
unit and confirm the recovery column. Explain what the two systemd unit
states tell you about the difference between a service you stopped and a
check that failed.

## 3. Change one guest setting and roll back

Shut down the guest through the [runbook][lab]. In the **host checkout**,
create a branch with `git switch -c lab-one-core`. Change `cores = 2;` to
`cores = 1;` in `hosts/lab/default.nix`. Run `git diff` and check that the
one-line change is all you intend. The lockfile and baseline build should
still match the original.

Follow the runbook’s changed-build commands with a separate output link.
Use the CPU change in place of the sample content edit. In the changed
**guest**, `nproc` should print `1` and `lab-health` should succeed. Shut
it down and boot the retained baseline link. `nproc` should print `2` and
Caddy should still be healthy. In your notes, describe why booting an older
build is independent of recovering data. The optional runbook backup drill
shows how to restore synthetic files separately.

## 4. Prepare the pull request

Treat the one-core change as a local practice change. Use it to draft a
pull request title and a short description that records what you changed,
the original commit, and the guest observations for baseline, outage,
recovery, changed build and rollback. Run `git diff --check` on the host.

For a useful follow-up, choose an available [infrastructure issue][issues],
then follow the [contribution guide][contributing] to claim it. Commit the
tested improvement on a branch in your fork and push that branch. When
opening a [pull request from your fork][fork], select `scoifa/infra:main` as
the base and your branch as the head. Include the issue link and your test
results. You need a GitHub account to claim and submit that follow-up.

## Clean up

Follow the [runbook][lab] to shut down the final guest and remove the named
result links. Confirm `git status --short` on the host shows only your own
practice edit, then keep it on the practice branch or discard the checkout
when you’re finished. Leave other checkouts and shared Nix store paths alone.

## Further reading

- [NixOS modules and configuration][nixos]
- [systemctl command reference][systemctl]
- [Caddy static file service][caddy]

[lab]: https://github.com/scoifa/infra/blob/HEAD/docs/nixos-lab.md
[infra]: https://github.com/scoifa/infra
[common]: https://github.com/scoifa/infra/blob/HEAD/modules/common.nix
[guest]: https://github.com/scoifa/infra/blob/HEAD/hosts/lab/default.nix
[issues]: https://github.com/scoifa/infra/issues
[contributing]: https://github.com/scoifa/.github/blob/HEAD/CONTRIBUTING.md
[fork]: https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork
[nixos]: https://nixos.org/manual/nixos/stable/#sec-changing-config
[systemctl]: https://www.freedesktop.org/software/systemd/man/latest/systemctl.html
[caddy]: https://caddyserver.com/docs/caddyfile/directives/file_server
