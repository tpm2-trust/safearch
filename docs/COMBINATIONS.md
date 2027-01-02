# Package groups and combinations

What a build holds, how layers are built and composed, and how a machine picks what it boots.

## Package groups

A group is what goes into a root on top of the base system:

| Group | What it adds | Where it is defined |
|---|---|---|
| `base` (always) | kernel (no Wi-Fi, Bluetooth or NVIDIA drivers), firmware for Intel, AMD GPUs and Realtek NICs (see below), Intel and AMD microcode, systemd, openssh, sudo, nftables, usbguard, cryptsetup, btrfs-progs, efitools + openssl (`safespace seal`), vim, tmux, qemu-guest-agent; users, ssh, hardening, volatile `/var` | `mkosi.conf`, `mkosi.extra/` |
| `docker` | Docker and containerd with their storage on a data disk at `/opt/docker`, the shipped images (`fetch-images.sh`) and their loader; users get the `docker` group. Docker is not started at boot (see [Docker](DOCKER.md#docker)) | `mkosi.profiles/docker/` |
| `xfce4-headless-vnc` | XFCE, TigerVNC on `localhost:5901` (through an ssh tunnel), firefox, vlc, gwenview, fonts, pulseaudio; VNC user and password (`safespace.env`) | `mkosi.profiles/xfce4-headless-vnc/` |
| `debug` | diagnostic tools: ethtool, dmidecode, pciutils, usbutils, lshw, iperf3, tcpdump, kexec-tools | `mkosi.profiles/debug/` |

Each group except `base` is a mkosi profile of its own name, with its packages, files
(`mkosi.extra/`) and service presets; `lib/groups.sh` knows the names and refuses unknown
ones. The image records its groups in `/usr/lib/safespace/groups`. A new group is a new
directory `mkosi.profiles/<name>/` plus its name in `GROUPS_KNOWN` in `lib/groups.sh`.

**Firmware** is chosen by package, not with the `linux-firmware` meta package (all its split
packages): `linux-firmware-intel` (i915/xe GPUs, Intel NICs), `linux-firmware-amdgpu` (AMD
GPUs/APUs since ~2012), `linux-firmware-realtek` (`rtl_nic/` for the usual onboard Realtek
Ethernet; the initrd carries it for the network boot). Not installed, so not downloaded
either: NVIDIA, Broadcom (bnx2/bnx2x server NICs; desktop tg3 needs none), Atheros and
MediaTek (Wi-Fi/Bluetooth), pre-2012 Radeon, AMD NPU/SEV/TEE (`linux-firmware-amd`), Cirrus, TI
and `linux-firmware-other` (among others ENE UB6250 card readers, Airoha and Microsemi PHYs). Of
the installed packages the module filter keeps only what the remaining drivers declare
(iwlwifi, rtw88/89 and rtl_bt go). The build fails if another firmware package comes back as
a dependency (`builds_check_firmware` in `lib/builds.sh`). A machine that needs one of the
others: its package in `mkosi.conf`, its name in `BUILDS_FIRMWARE_ALLOWED`. Microcode for
both vendors (`intel-ucode`, `amd-ucode`) is in the UKI; `compose_check` refuses a UKI
without either.

`debug` is a group like the others because it only adds packages: no setting of the image
depends on it (`tests/run.sh groups` checks that its profile is a package list and nothing
else refers to it). Under the kernel lockdown (`lockdown=integrity`,
[SECURITY.md](../SECURITY.md)) `kexec-tools` can only start signed kernels and `lshw` loses its
`/dev/mem` fallback (less detail); `dmidecode` reads `/sys/firmware/dmi` and is unaffected.

## Combinations: the whole stack in one build

`COMBINATIONS=` in `safespace.conf` lists what a build holds, `<name>=<groups>`, space
separated. The default holds three; others are a line in `safespace.local.conf` away:

| Combination | Groups | In the default |
|---|---|---|
| `root` (the default: booted without a selection) | base | yes |
| `containers` | base, docker | yes |
| `debug` | base, debug | yes |
| `remotedesktop` | base, xfce4-headless-vnc | no |
| `remote-workstation` | base, docker, xfce4-headless-vnc | no |

**Each group is a layer, built once** (`lib/layers.sh`). A combination is a chain of layers,
the base first, then its groups in the order `COMBINATIONS` names them; a group lies on the
same layer in every combination (otherwise `build.sh` refuses), so `root=base`,
`containers=base,docker` and `debug=base,debug` are three layers: base, docker on base, debug
on base. `sudo ./build.sh`:

1. builds the base as a tree (pacman's database kept), then the base's image on a copy of
   that tree: the UKI, the initrd and systemd-boot (every combination's), and the base's own
   erofs root with its dm-verity tree;
2. builds every further layer as a tree on a copy of the one below it (mkosi `BaseTrees=`,
   the chain's groups as profiles), and takes as the layer exactly what is new or differs
   from the tree below (type, mode, owner, content, xattrs; `lib/layertree.py`) - the base
   as the machine gets it: its image, unpacked;
3. refuses a layer that changes a package below it, deletes a path of it, or touches the
   kernel; **proves** that the layers stacked as the initrd stacks them are the combination
   built in full, file for file; and makes each layer an erofs image with its dm-verity tree;
4. composes the build, `mkosi.output/combined_<version>/`:
   - one signed UKI (`boot.efi`): kernel, initrd and microcode of the base, built with ukify
     from the image's own systemd-stub, signed with the db key and with signed expected PCRs.
     Its command line names every layer with its root hash, `safespace.layer.<layer>=<hash>`,
     and every combination as its chain, `safespace.root.<name>=<layer>,<layer>...` (no
     `roothash=`, no `root=`); its os-release is named `safespace <version>`, without a
     combination (systemd-boot shows that name);
   - per layer `root-<layer>.img`, `root-<layer>.verity`, `roothash-<layer>`; per combination
     `manifest-<name>.json`; one `layout.sfdisk` with the ESP and a data/verity pair per layer
     (partitions `root-<layer>`, `root-<layer>-verity`, UUIDs from each root hash).

The roots are not shipped whole: the base once, each group's layer once. All combinations run
the same kernel and initrd (the base's). Before the build counts as built, `build.sh` checks
the composed UKI again: signed by exactly the exported `db.pem`, `lockdown=integrity` on its
command line, no `roothash=` or `root=`, every layer with its own hash and every combination
with its chain, in order, signed expected PCRs, and a partition table that names every pair
by its hash. `release.sh` releases it (`COMBINATIONS=` and `LAYERS=` in `release`), the
server checks every layer against its signed hash, `burn.sh` writes all pairs onto the stick.
Over the network a machine downloads only the layers it boots; from a stick only those pairs
are opened.

**Which root boots** is decided in the initrd (`mkosi.initrd.conf/.../select`), first match:

1. `safespace.select=<name>` on the command line
2. EFI variable `SafespaceSelectOnce-8a3e6c1d-4b2f-4e9a-b7d5-1c0f9e2a6b34`: this boot only,
   the initrd deletes it before opening the root
3. EFI variable `SafespaceSelect-8a3e6c1d-…`: the persistent preselection
4. the first combination (`root`)

Without any `safespace.root.<name>=` on the command line the initrd opens nothing.

On the machine, one command, `safespace` (`safespace --help`):

```sh
safespace                              # the overview: combinations, Secure Boot, TPM, identity
safespace select                       # combinations of this build, the booted one, the preselection
sudo safespace select containers       # boot containers from the next boot on
sudo safespace select root --once      # next boot only
sudo safespace select --default        # back to the first combination
```

The machine's identity stays with its combination: another one boots with aSSH's temporary
host key (`debug` for a look around, say); a new identity for it is `safespace identity
clear` and a boot ([Machine identity](MACHINE-IDENTITY.md#machine-identity)).

**Which root is booted** is visible on the machine: every root names itself at build time
(`mkosi.postinst`), so the name is that of the verified root, not of the selection.
`PRETTY_NAME` in `/usr/lib/os-release` is `safespace <version> <combination>`, e.g.
`safespace 20261020-1250 containers` (`VARIANT_ID=<combination>`; `ID=arch` and `NAME` stay
Arch's), shown by systemd's "Welcome to …", the console login banner (`/etc/issue`, with
the whole `safespace` overview below it: `safespace-issue.service`) and `hostnamectl`; `/usr/lib/safespace/combination` holds the name alone. The initrd is common to
all combinations and keeps Arch's name.

So a machine is sealed once on the default (`safespace seal`), then preselected. The variable
only **names** a combination; its root hash always comes from the signed command line, so
whoever can write the variable (root on the machine, or the firmware setup without a
password) can choose between the signed roots, never boot an unsigned one. A variable naming
a combination this build does not have (renamed or removed in `COMBINATIONS`) boots the first
combination, and says so on the console, in `safespace` and at the login until the variable is
changed (`safespace select --default`, or another name). Such a boot makes no new identity. An
unknown `safespace.select=` still stops the boot: that is the signed command line itself. The
choice is measured into the TPM (PCR 15): only the combination a sealed machine belongs to gets
its identity ([Machine identity](MACHINE-IDENTITY.md#machine-identity)).

Tested by `tests/run.sh` (sections `compose`: the composed UKI and every check of
`compose_check`, the selection order; `netroot`: only the selected root downloaded; `stick`,
`server`: all pairs) and `tests/vm.sh` (step `select` on the sealed firmware: every
combination booted once, its name and groups checked).
