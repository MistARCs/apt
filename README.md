# MistARCs APT repository

Signed Debian packages of [MistARCs](https://github.com/MistARCs/code): the
program and its plugins.

> **Alpha / test channel.** MistARCs is in alpha. There are no packages here
> yet; this repository is being set up. Do not rely on it for real data.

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

The exact steps for Tails (persistent source list, where the key lives,
`tor+https` source) follow with the first package, once they are tested in
Tails.

## Layout

A plain APT repository served by GitHub Pages:

```text
dists/stable/Release, InRelease, Release.gpg   signed index
dists/stable/main/binary-amd64/Packages(.gz)  package list
pool/main/m/mistarcs/*.deb                     packages
```
