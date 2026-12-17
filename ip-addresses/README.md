# Learn IPv4 loopback and subnet prefixes

Find your own loopback address, then use sample addresses to predict which
ones share a subnet. Allow about 15 minutes. Use a Linux or WSL terminal
with `ip` and Python 3. Tested with Bash, iproute2 and Python 3.14 on
x86-64 Linux in an isolated network namespace.

## Find loopback

```sh
ip -4 address show dev lo
```

Look for `inet 127.0.0.1/8`. Loopback addresses refer to this machine.
A web server listening only on `127.0.0.1` receives connections from
programs on the same machine. See the
[local web server lab](https://github.com/scoifa/infra/blob/main/docs/first-lab.md)
to make a request to a loopback listener.

## Work through a prefix

An IPv4 prefix gives the number of bits that identify the network. For
`192.0.2.17/28`, the network is `192.0.2.16/28` and covers addresses
`192.0.2.16` through `192.0.2.31`. Therefore `192.0.2.18` is within
the prefix and `192.0.2.34` is outside it. An address in the subnet is
a mathematical result. A real connection also needs a path to the service
and a listener accepting it.

```sh
python3 - <<'PY'
from ipaddress import ip_address, ip_interface

network = ip_interface("192.0.2.17/28").network
print(network)
for address in ("192.0.2.18", "192.0.2.34"):
    print(address, ip_address(address) in network)
PY
```

Expect `192.0.2.16/28`, then `True` for the first address and `False`
for the second.

## Predict another subnet

For `198.51.100.65/27`, predict whether `198.51.100.94` and
`198.51.100.96` share its prefix. A `/27` spans 32 IPv4 addresses.
Edit the example's interface and two test addresses, then run it again.
You should see `198.51.100.64/27`, with `True` for `.94` and `False`
for `.96`.

The commands compute with documentation addresses and inspect loopback.
They create no files or listeners, so there is nothing to clean up.

- [Python IP address library](https://docs.python.org/3/library/ipaddress.html)
- [IPv4 addresses reserved for documentation](https://www.rfc-editor.org/rfc/rfc5737)
