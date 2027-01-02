# Configuration

`safespace.conf`, the identity's policy, and the package source.

## The configuration: `safespace.conf`

One file holds everything a build can be told, each key with its default and its meaning:
[`safespace.conf`](../safespace.conf) (tracked). This host's choices go into
`safespace.local.conf` (gitignored), whose keys win; `build.sh --config FILE` adds one more
layer on top (the integration test). The files are parsed, not sourced: `KEY=VALUE`, `#`
comments, only the keys below - an unknown key is an error, nothing in them runs. Read by
`build.sh`, `release.sh` and `update-snapshot.sh` (`lib/conf.sh`); a leftover file of before
(`netboot.conf`, `release.conf`, `repos.local.conf`, ...) stops them, so that none of its
keys is dropped without a word.

| Key | Default | What |
|---|---|---|
| `COMBINATIONS` | `root=base containers=base,docker debug=base,debug` | the combinations, the first is the default ([Combinations](COMBINATIONS.md#combinations-the-whole-stack-in-one-build)) |
| `USERS` | `users.conf` | the users and their ssh keys, a file inside the checkout |
| `SNAPSHOT`, `MIRROR` | `latest`, `https://ftp.fau.de/archlinux` | the package source ([below](#package-source-snapshot-and-mirror)) |
| `NETROOT_URL` | empty: sticks only | the distribution servers' share, signed into the UKI (`--url` wins) |
| `RELEASE_TARGETS` | empty: stage only | where `release.sh` pushes without `--push` |
| `EROFS_WORKERS` | all CPUs | threads for the erofs compression (`--workers` wins) |
| `SBCTL_CONFIG` | the host's sbctl | a dedicated Secure Boot key set ([Secure Boot keys](SECURE-BOOT.md#secure-boot-keys)) |
| `IDENTITY_SLOTS` | `0,2,4,7+11 7+11` | aSSH's slots, in order: the PCRs as at the creation, `+11` PCR 11 signed by the build |
| `MACHINE_ID_PCRS` | `7,15+11` | the machine-id's seal |
| `KEY_TYPES` | `rsa2048,p256` | the CA's and the host key's types, the first the TPM takes |
| `PCR_BANK` | `auto` | SHA-256, or SHA-1 where only that is active and allowed |

**The identity's policy is decided on the build host** and written into the image, never
configured on a machine (the image is signed and read-only): `build.sh` writes
`/etc/assh/assh.conf` (from `lib/assh.conf.in`) and `/usr/local/lib/safespace/settings`
(the constants the image's scripts share, and the machine-id's PCRs) into the root and the
initrd alike, and aSSH checks its file before the build goes on. `build.sh` refuses a policy
that weakens the identity: every slot and the machine-id need PCR 7 (Secure Boot), the
machine-id PCR 15 (the combination); no slot takes PCR 15, which the CA's own policy holds
(its open value, closed by the agent); only PCR 11 can be signed, and the machine-id needs it
(it unseals only in the build's initrd); PCRs 0 to 22, not 16. `safespace identity` shows the
policy an image was built with. **A changed policy applies to identities made after it**:
the machine-id's seal is in its credential and the CA's slots were approved at its creation,
so an existing identity keeps its own (a slot it never approved certifies nothing: a
temporary host key); `safespace identity clear` and a reboot make one under the new policy.
`build.sh` notes when the policy differs from the last build's (`build.json`).

## Package source: snapshot and mirror

`build.sh` takes `SNAPSHOT=` and `MIRROR=` from `safespace.conf` (and `safespace.local.conf`,
which wins). mkosi's own `--mirror`/`--snapshot` are refused on the `build.sh` command line,
so the configuration is the only source. Before a build, `build.sh` fetches `core.db` from the resulting URL and stops
with the expected layout if it is not there.

`MIRROR=` is a base URL **without** `$repo/os/$arch`; mkosi appends the repository path:

| `SNAPSHOT=` | `MIRROR=` | URL mkosi uses per repository |
|---|---|---|
| `2026/10/17` | empty | `https://archive.archlinux.org/repos/2026/10/17/$repo/os/$arch` |
| `2026/10/17` | archive mirror `URL` | `URL/repos/2026/10/17/$repo/os/$arch` |
| `latest` | empty | `https://fastly.mirror.pkgbuild.com/$repo/os/$arch` |
| `latest` | pacman mirror `URL` | `URL/$repo/os/$arch` |

- A normal pacman mirror only works with `SNAPSHOT=latest`. Take its line from
  `/etc/pacman.d/mirrorlist` and drop `/$repo/os/$arch`:
  `Server = https://ftp.fau.de/archlinux/$repo/os/$arch` → `MIRROR=https://ftp.fau.de/archlinux`.
  `https://ftp.fau.de` alone misses the `/archlinux` directory; with `$repo/os/$arch` in it
  the path is doubled. With a date, a normal mirror fails because it has no `/repos/<date>/`.
- With a date, `MIRROR` has to be an Arch Linux Archive mirror (serves `/repos/YYYY/MM/DD/`
  and `/repos/last/lastsync`).
- `latest` pins nothing: mkosi reuses the incremental cache while the configuration is
  unchanged, so build with `-f` to get the current packages. Changing `SNAPSHOT` or `MIRROR`
  invalidates the incremental cache (both are part of mkosi's cache manifest);
  `mkosi.pkgcache/` is kept.
- `./update-snapshot.sh` sets `SNAPSHOT=` in `safespace.conf` to the newest archive day (asked from
  `MIRROR`, else archive.archlinux.org); `latest` becomes a date again.
- Running `mkosi build` directly bypasses `build.sh` and installs from the current
  repositories (no snapshot); build with `build.sh`.
