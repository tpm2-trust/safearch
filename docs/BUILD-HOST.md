# Build host

Builds, their directories and caches, and releasing them.

## Build host

### Builds

Every build gets a directory of its own, named by its build time. Builds wait there until
they are released (or pruned), any number of them:

```
mkosi.output/
├── combined_20261019-0930/
│   ├── boot.efi                     the signed UKI (sticks and network), all combinations
│   ├── systemd-boot.efi             the signed systemd-boot, \EFI\BOOT\BOOTX64.EFI on a stick
│   ├── layout.sfdisk                a stick's partition table (UUIDs derived from the root hashes)
│   ├── root-<layer>.img, .verity    per layer: its erofs image and its dm-verity hash tree
│   ├── roothash-<layer>             its root hash (also on the UKI's signed command line)
│   ├── manifest-<name>.json         per combination: its packages
│   ├── vnc-password-<name>          (xfce4-headless-vnc) the generated VNC password, 0600
│   ├── build.json                   combinations, layers, start/end, snapshot + mirror, commit
│   │                                (+ uncommitted changes?), signing certificate, packages, sizes
│   └── released.log                 one line per push: time, target
└── combined_20261019-1012/ …
```

The directory name is **the build**: `list`, `release.sh --build`, the release and the
servers' `status` show it. The image version inside stays the timestamp; a second build in the
same minute gets the seconds too. After the build the directory belongs to the user who ran
`sudo`, so everything below works without root.

**The parts:** in `mkosi.output/.parts-<version>/` - every mkosi run with its log there, every
step's time in `build.sh`'s output. For the base mkosi builds a disk image as usual (ESP,
root, verity); right after its run `build.sh` keeps only the parts (`builds_finalize` in
`lib/builds.sh`): it takes the signed systemd-boot and the partition table (`sfdisk -d`) out
of the image, then deletes the image and mkosi's separate initrd copy. The layers' trees and
images are made next to it (`lib/layers.sh`). `lib/compose.sh` then makes the build from them
and the parts directory goes. A build is the base (~400 MiB) plus its layers (docker ~100 MiB,
debug a few MiB).

```sh
./build.sh list                              # all builds: built at, snapshot, packages, size, last release
./build.sh show combined_20261019-1012       # build.json readable, the package lists, where it was released
./build.sh diff combined_20261019-0930 combined_20261019-1012   # per combination: + added, - removed, ~ upgraded
./build.sh prune                             # keep the newest 3 (--keep N, --yes)
sudo ./build.sh purge-cache                  # drop mkosi's image cache (--packages: also the downloads)
```

`build.sh` only builds; a combination's resolved configuration is mkosi's own:
`mkosi --profile=docker --profile=xfce4-headless-vnc summary`.

`prune` never deletes the build last released to a target, and removes the leftovers of
failed builds (directories without `build.json`). **Caches:** the downloaded packages
(`mkosi.pkgcache/`) serve every combination; mkosi's image cache (`mkosi.cache/`) holds the
installed system of one package list, so each combination installs again from the local
packages (no downloads). `purge-cache` starts both over when they are suspect or too big.

### Every release

```sh
sudo ./build.sh                                   # the whole stack; -f to rebuild unchanged packages
./release.sh --build combined_20261019-1012       # exactly this build
./release.sh                                      # the newest build
```

Targets: `RELEASE_TARGETS=` in `safespace.local.conf`, or `--push safespace@dist1 --push …`
(a build from another directory, `--builds`, as the test's, goes only where `--push` says). Before
pushing, `release.sh` prints the build it picked (combinations, built at, snapshot, commit,
packages) and warns if a newer build was never released. Every push is
appended to the build's `released.log`.

`release.sh` stages the build's parts in `mkosi.release/` as hardlinks (nothing copied or
unpacked) with `cmdline` (the UKI's signed command line, readable), `release` (VERSION, BUILD,
COMBINATIONS, BUILT, SNAPSHOT, COMMIT, PACKAGES) and `SHA256SUMS`, checks it exactly as the
servers will (signatures against `db.pem`, `lockdown=integrity` on the signed command line,
every root image against its signed root hash, the partition table; `lib/verify.sh`), and pushes it into the share of every target, the file `release`
last. Machines take the new release on their next boot; a running machine is unaffected, it
has everything in RAM.

**Going back** is releasing an older build again: `./release.sh --build <build>`
(`./build.sh list` shows them, with their last release).

**A machine that downloads during a release:** it may get the old `boot.efi` and then the new
`root-<layer>.img`. dm-verity refuses that, as it must; the initrd sees that the server now has
another release (a `roothash-<layer>` that is not the signed one) and reboots after 10 s, and the firmware loads the new
`boot.efi`. If no server answers with this UKI's release and the image is refused anyway, it
stops with an error instead (no reboot loop).

**Try a build first:** release it to a test server of its own (a second distribution server
or the build host, `--push`), with a test machine that boots from it, or write a stick.
