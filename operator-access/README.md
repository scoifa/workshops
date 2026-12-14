# Verify SSH access on a private link

Configure and test operator access between two disposable NixOS guests. You’ll
verify a server’s identity through its console, authorize a throwaway client
key, and use the console to recover a stopped SSH service.

## Before you begin

- Use an x86-64 Linux environment with Git, Nix with flakes enabled, and
  access to KVM. Check `uname -m`, `nix --version` and
  `test -r /dev/kvm && test -w /dev/kvm` on the host. On WSL 2, keep your
  checkout on the Linux filesystem. The [first lab][first-lab] explains Nix
  and virtualization setup.
- Use a learner-owned machine with enough disk space for two NixOS guests.
  The initial checkout and uncached Nix downloads need Internet access.
  The exercise itself uses two QEMU test links and no host port forwarding.
- Use the guest commands below only in the test driver. The lab needs no
  SCOIFA account, hardware or existing SSH keys.

The walkthrough was tested on x86-64 Ubuntu 22.04 under WSL 2 with Nix
2.36.0 and KVM.

## 1. Start the guests and predict access

On the host, clone [`scoifa/infra`][infra] into a fresh directory and enter
the checkout. Build the [operator test][test] driver. A temporary directory
keeps the driver link and its command history together.

```sh
git clone https://github.com/scoifa/infra.git scoifa-infra
cd scoifa-infra
git rev-parse --short HEAD
lab_dir=$(mktemp -d "${TMPDIR:-/tmp}/scoifa-operator.XXXXXXXX")
nix build .#node-operator-test.driver --no-update-lock-file --out-link "$lab_dir/driver"
```

Start the regular driver in interactive mode after the build succeeds.

```sh
(
  cd "$lab_dir" || exit 1
  unset QEMU_OPTS QEMU_NET_OPTS
  TMPDIR="$lab_dir" ./driver/bin/nixos-test-driver --interactive
)
```

The `target` guest runs SSH when you enable the commissioning profile. The
`client` guest sends the SSH requests. In the [test configuration][test],
find the `commissioning` specialization and the two test VLANs. Predict
which link should accept TCP port 22 once you enable operator access.

At the driver’s Python prompt, start both guests and check the baseline.
The driver executes `target.succeed` through the test console. That console
still works when SSH is down.

```python
start_all()
target.wait_for_unit("multi-user.target")
client.wait_for_unit("multi-user.target")
client.wait_until_succeeds("ping -c 1 -W 1 192.168.1.2 && ping -c 1 -W 1 192.168.2.2", timeout=30)
print(target.succeed("ip -br -4 address show scope global"))
baseline = target.succeed("readlink -f /run/current-system").strip()
target.succeed('test -z "$(ss -H -ltn sport = :22)"')
client.fail("nc -z -w 3 192.168.1.2 22")
```

Expect `eth1` at `192.168.1.2` and `eth2` at `192.168.2.2` on `target`.
The client can reach both addresses, but port 22 is closed. `client.fail`
checks that the command fails as expected.

## 2. Verify the host and authorize your client

Activate the temporary specialization on `target`. Read the server’s public
key and fingerprint through its console, then create a dedicated known-hosts
file on `client`. Verify that both fingerprint commands show the same
`SHA256:` value.

```python
from shlex import quote
target.succeed(f"{baseline}/specialisation/commissioning/bin/switch-to-configuration test")
target.wait_for_unit("sshd.service")
print(target.succeed("ssh-keygen -l -f /etc/ssh/ssh_host_ed25519_key.pub"))
host_key = target.succeed("cat /etc/ssh/ssh_host_ed25519_key.pub").strip()
client.succeed("install -d -m 0700 /root/scoifa-ssh-lab")
host_record = quote(f"192.168.1.2 {host_key}")
client.succeed(f"printf '%s\n' {host_record} > /root/scoifa-ssh-lab/known_hosts")
print(client.succeed("ssh-keygen -l -f /root/scoifa-ssh-lab/known_hosts"))
```

Generate a key on `client` for this exercise. Keep the private key there.
Try a login with the new key before authorizing it. The known host check
should pass and the login should report `Permission denied (publickey)`.

```python
client.succeed("ssh-keygen -q -t ed25519 -N '' -C scoifa-exercise -f /root/scoifa-ssh-lab/operator")
ssh = ("ssh -F /dev/null -o BatchMode=yes -o ConnectTimeout=4 "
       "-o StrictHostKeyChecking=yes -o IdentitiesOnly=yes "
       "-o UserKnownHostsFile=/root/scoifa-ssh-lab/known_hosts "
       "-o GlobalKnownHostsFile=/dev/null -o UpdateHostKeys=no "
       "-i /root/scoifa-ssh-lab/operator operator@192.168.1.2")
status, output = client.execute(f"{ssh} id -un 2>&1")
assert status != 0 and "Permission denied (publickey)" in output
```

Send only the new **public** key to `target` for the named, non-admin
`operator` account. Check that the destination is unused before proceeding.
Successful login prints `operator`. The group listing should omit `wheel`.

```python
client_key = client.succeed("cat /root/scoifa-ssh-lab/operator.pub").strip()
authorized_keys = "/home/operator/.ssh/authorized_keys"
target.succeed(f"test ! -e {authorized_keys}")
target.succeed("install -d -m 0700 -o operator -g users /home/operator/.ssh")
target.succeed(f"printf '%s\n' {quote(client_key)} | "
               f"install -m 0600 -o operator -g users /dev/stdin {authorized_keys}")
print(client.succeed(f"{ssh} id -un"))
groups = client.succeed(f"{ssh} id -nG").split()
assert "wheel" not in groups
print(groups)
```

In your notes, identify whose identity each of the two keys proves. The
[operator-access module][operator-module] opens SSH on the selected link
and installs a separate synthetic fixture key for the automated test. Your
throwaway key went into the test account’s `authorized_keys` through the
console so you could observe authorization before and after the copy.

## 3. Diagnose a blocked link and recover SSH

Check port 22 on the two test addresses from `client`. Compare the results
with the `scoifa.management.interface` setting in [the test][test]. The
management link works. The other link still drops SSH even while the service
works on `eth1`.

```python
client.succeed("nc -z -w 3 192.168.1.2 22")
client.fail("nc -z -w 3 192.168.2.2 22")
target.succeed("systemctl stop sshd.service")
client.fail("nc -z -w 3 192.168.1.2 22")
print(target.succeed("journalctl -u sshd.service -n 8 --no-pager"))
target.succeed("systemctl start sshd.service")
target.wait_for_unit("sshd.service")
assert client.succeed(f"{ssh} id -un").strip() == "operator"
```

Explain how you would distinguish three findings in this lab. An SSH
authentication error means you reached the service. An SSH connection
failure on only one interface points to the link or firewall. A missing
listener on the target console explains why SSH stopped working everywhere.

## 4. Remove temporary access

Remove the public key you installed and confirm the client can no longer
authenticate with that key. Switch back to the baseline, confirm the
management port is closed, then stop both guests. Verify access is still
closed after the target shuts down.

```python
target.succeed(f"rm -- {authorized_keys}")
client.fail(f"{ssh} id -un")
client.succeed("cd /root/scoifa-ssh-lab && rm -- operator operator.pub known_hosts",
               "rmdir /root/scoifa-ssh-lab")
target.succeed(f"{baseline}/bin/switch-to-configuration test")
target.succeed("test ! -e /etc/scoifa-commissioning")
client.fail("nc -z -w 3 192.168.1.2 22")
target.shutdown()
client.fail("nc -z -w 3 192.168.1.2 22")
client.shutdown()
```

Press Ctrl+D and confirm the exit when the driver asks. On the host, remove
the two disposable guest states, the driver link and the driver’s local
history from the exercise directory.

```sh
(
  cd "$lab_dir" || exit 1
  test -L driver || exit 1
  rm -rf -- shared-xchg vm-state-client vm-state-target
  rm -f -- driver .nixos-test-history
)
rmdir -- "$lab_dir"
```

## Further reading

- [SCOIFA operator commissioning runbook][runbook]
- [OpenSSH client configuration][ssh]
- [NixOS test driver manual][driver]

[infra]: https://github.com/scoifa/infra
[first-lab]: https://github.com/scoifa/infra/blob/main/docs/first-lab.md
[test]: https://github.com/scoifa/infra/blob/main/tests/node-operator.nix
[operator-module]: https://github.com/scoifa/infra/blob/main/modules/operator-access.nix
[runbook]: https://github.com/scoifa/infra/blob/main/docs/node-01.md#operator-ssh
[ssh]: https://man.openbsd.org/ssh_config
[driver]: https://nixos.org/manual/nixos/stable/#sec-running-nixos-tests-interactively
