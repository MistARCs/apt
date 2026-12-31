# MistARCs APT repository

Signed Debian packages of [MistARCs](https://github.com/MistARCs/code): the
program and its plugins.

> **Alpha / test channel.** MistARCs is in alpha: the packages here are
> snapshots for testing. Do not rely on them for real data yet.

## Signing key

Every release of this repository is signed with this key:

```text
MistARCs APT signing key
ed25519, expires 2029-12-29
B453 B253 C1DD E00F 3DBF  6CEB C6F4 37CA C35F D599
```

The public key is [`mistarcs-archive-keyring.asc`](mistarcs-archive-keyring.asc).
Check the fingerprint against a second source (the project's README or
website) before you trust it. The private key never leaves its owner's
machine: packages are signed locally, not on GitHub.

## Debian / Ubuntu

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://mistarcs.github.io/apt/mistarcs-archive-keyring.asc \
  | gpg --dearmor | sudo tee /etc/apt/keyrings/mistarcs.gpg >/dev/null
gpg --show-keys /etc/apt/keyrings/mistarcs.gpg   # compare the fingerprint
echo "deb [signed-by=/etc/apt/keyrings/mistarcs.gpg] https://mistarcs.github.io/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/mistarcs.list
sudo apt update && sudo apt install mistarcs
```

## Tails

Tails can keep an extra APT source and reinstall packages at every start
through its Persistent Storage ("Additional Software"). Tails warns that
additional APT repositories "might break the security built into Tails";
read its documentation first:
<https://tails.net/doc/persistent_storage/additional_software/>.

Tested in Tails 7.19.1 (start Tails with an administration password, connect
to Tor). In Tails only the desktop user `amnesia` may use Tor's SOCKS port,
so the key is downloaded as amnesia; the source must be a real file under
`/etc/apt/sources.list.d` (Tails checks every installation against it):

```sh
# as amnesia
curl -fsS --socks5-hostname 127.0.0.1:9050 -o /tmp/mistarcs.asc \
  https://mistarcs.github.io/apt/mistarcs-archive-keyring.asc
gpg --show-keys /tmp/mistarcs.asc            # compare the fingerprint
sudo install -d -m 0755 /etc/apt/keyrings
sudo gpg --dearmor -o /etc/apt/keyrings/mistarcs.gpg /tmp/mistarcs.asc
echo "deb [signed-by=/etc/apt/keyrings/mistarcs.gpg] tor+https://mistarcs.github.io/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/mistarcs.list
sudo apt update && sudo apt install mistarcs
```

Without Persistent Storage this lasts until Tails shuts down. Keeping the
source, the key and the package across restarts (Persistent Storage,
Additional Software) is being tested.

## Layout

A plain APT repository served by GitHub Pages:

```text
dists/stable/Release, InRelease, Release.gpg   signed index
dists/stable/main/binary-amd64/Packages(.gz)  package list
pool/main/m/mistarcs/*.deb                     packages
```
