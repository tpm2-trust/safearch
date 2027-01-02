# Internals

What differs from a plain mkosi build, and which file does what.

## What differs from a plain mkosi build

Everything below is on top of what `mkosi build` with `Distribution=arch` and stock Arch
packages would give you. Stock Arch defaults (e.g. the nftables ruleset in
`/etc/nftables.conf`: input policy drop, ssh allowed) are not listed.

### Build configuration (`mkosi.conf`, `mkosi.profiles/`, `safespace.conf`)

`mkosi.conf` holds the whole image, for both boot paths; `mkosi.profiles/<group>/` add the
package groups, which mkosi merges in when the profile is active (`build.sh` passes a
combination's groups as `--profile=<group>`).

| Setting | Why |
|---|---|
| `ImageId=safespace-arch` | in the file names mkosi writes; `build.sh` renames the parts to short names in the build's directory |
| `Format=disk`, `Bootable=yes` | bootable GPT image |
| `Bootloader=systemd-boot` | mkosi's default for this setup would be a bare UKI as `\EFI\BOOT\BOOTX64.EFI`. Some firmware resets when its boot manager starts a 90 MiB UKI directly, but loads it fine for systemd-boot (see ["Troubleshooting"](TROUBLESHOOTING.md)) |
| `ElTorito=no` | mkosi 27 adds an ISO9660/El Torito header for CD boot by default; a stick boots via GPT |
| `SecureBoot=yes`, `SecureBootKey`/`Certificate` from `/var/lib/sbctl`, `SecureBootSignTool=systemd-sbsign`, `SecureBootAutoEnroll=no` | systemd-boot and the UKI are signed with the sbctl `db` key; no systemd-boot auto-enrollment files on the ESP (`safespace seal` does enrollment) |
| `SignExpectedPcr=yes`, `SignExpectedPcrKey`/`Certificate` in `/var/lib/safespace/pcr-signing/` | the UKI carries signed expected PCR 11 values and the PCR public key (`.pcrsig`, `.pcrpkey`): systemd's NvPCRs can be set up, and TPM secrets can be bound to "a UKI signed by this host". Own key, created by `build.sh` on the first build (root-only, never in the image) |
| `Verity=hash` | dm-verity root; the root hash is on the signed kernel command line, no signature partition needed |
| `SplitArtifacts=uki,roothash,partitions`, `ManifestFormat=json` | the UKI, the root hash, the root and verity partitions as separate files, and the package list; `build.sh` keeps only these (plus systemd-boot and the partition table) and deletes the disk image |
| `CompressOutput=no` | the parts are kept and shipped as they are (the root is erofs, compressed already) |
| `OutputDirectory=mkosi.output` | outputs out of the project root |
| `--snapshot=`/`--mirror=` from `safespace.conf` | set by `build.sh`, not in `mkosi.conf`: pinned Arch Linux Archive day or `latest`, default or own mirror (see ["Package source"](CONFIGURATION.md#package-source-snapshot-and-mirror)) |
| `Incremental=yes`, `CacheDirectory=`, `PackageCacheDirectory=` | two cache levels: downloaded packages and the installed system |
| `Environment=SYSTEMD_REPART_MKFS_OPTIONS_VFAT=-S512` | FAT with 512-byte sectors (many firmwares don't read 4K-sector FAT on USB), while erofs and verity keep 4K blocks |
| `Ssh=never` | no sshd-over-vsock units for `mkosi vm` |
| `Hostname=`, `Locale=`, `Keymap=`, `Timezone=` | safespace, en_US.UTF-8, us, UTC |
| `KernelModules=` (all but Wi-Fi, Bluetooth, nouveau/nova), `FirmwareFiles=-nvidia/` | every network client downloads its whole root (and holds it in RAM); modules and firmware are zstd already, so erofs cannot shrink them, and they were 2/3 of the base root. With a module filter mkosi keeps only the firmware the remaining modules declare, plus microcode. The image has no Wi-Fi tools; a headless machine needs no nouveau. Applied on every build, after mkosi's cache |
| `RemoveFiles=` `/usr/include`, docs, man/info pages; `mkosi.postinst`: locales other than `en`/`en_US` | nothing on a read-only machine without compilers reads them. Not `WithDocs=no`/pacman `NoExtract`: mkosi's cache manifest does not cover them, so a cached tree would keep the files |
| `mkosi.version` | `ImageVersion` is the build timestamp, so every build gets its own directory. `build.sh` runs it once and passes `--image-version` |
| `mkosi.local.conf.example` | raw mkosi settings of this host (everything safespace decides is in `safespace.conf`) |

### Disk layout (`mkosi.repart/`)

| File | Partition |
|---|---|
| `00-esp.conf` | 512 MiB FAT32 with systemd-boot and the UKI only (not split out: the build keeps systemd-boot and the UKI themselves, `burn.sh` creates the ESP). Excluded: `intel-ucode.img` (the UKI has its microcode), `loader/` (no loader.conf, no type 1 entries, no random seed), `\EFI\systemd\` (only needed for NVRAM boot entries), `BOOTIA32.EFI` |
| `10-root.conf` | erofs, zstd level 12, `Minimize=best`; without `/var`, `/efi`, `/boot` |
| `11-root-verity.conf` | dm-verity hash tree for root |

The partition table of this image is what the build keeps as `layout.sfdisk` and what
`burn.sh` writes onto a stick.

### Kernel command line (`KernelCommandLine=`, signed into the UKI)

| Option | Effect |
|---|---|
| `systemd.volatile=state` | `/var` is a tmpfs |
| `usbcore.authorized_default=0` | the kernel authorizes no USB device by itself |
| `systemd.credentials_boot_policy=strict` | no null-key credentials from the ESP |
| `systemd.sysext=0`, `systemd.confext=0`, `rd.systemd.sysext=0`, `rd.systemd.confext=0` | no extension images over `/usr` and `/etc` |
| `systemd.firstboot=off` | no first-boot questions |
| `lockdown=integrity` | kernel lockdown: no unsigned kexec or modules, no `/dev/mem`, MSR writes, `iopl`, hibernation; the Arch kernel does not enable it under Secure Boot by itself. `mkosi.postoutput` refuses a UKI without it ([SECURITY.md](../SECURITY.md)) |
| `ro`, `systemd.verity=no`, `rd.systemd.verity=no`, `systemd.gpt_auto=0`, `rd.systemd.gpt_auto=0`; no `root=` | the initrd opens the layers itself and mounts their stack at `/sysroot`, on either path (`usb-bootdev` or `netroot`, both with `--panic-on-corruption`), so systemd's verity and partition generators stay out of it |
| `safespace.netroot=<url>/` | where `netroot` fetches `roothash-<layer>`, `root-<layer>.verity` and `root-<layer>.img` (from `NETROOT_URL`); signed, so it cannot be redirected. Without it the build boots from sticks only |
| `safespace.layer.<layer>=<hash>` | one per layer, set by `lib/compose.sh` instead of mkosi's `roothash=`; the initrd opens only a layer named here, with this hash |
| `safespace.root.<name>=<layer>,<layer>...` | one per combination: its chain of layers, bottom first; the initrd stacks exactly these |

### Initrd (`mkosi.initrd.conf/`, `InitrdPackages=`, `KernelInitrdModules=`)

- One initrd for both paths: `coreutils`, `sed`, `kmod`, `curl`, `cryptsetup`, `iproute2`,
  `openssh` (`ssh-keygen`, for the machine identity) for the scripts below; sysext/confext units masked in the initrd as well;
  `CompressLevel=19`. Drivers: one explicit list instead of mkosi's default set (dm-verity,
  loop, erofs, overlay, crypto, virtio for QEMU, USB host controllers, USB storage, MMC and card
  readers, client ethernet and PHY, in `mkosi.conf`). Removed, to keep the UKI small
  ([NETBOOT.md](../NETBOOT.md), "Size of the network UKI"): filesystem tools, systemd tools without a job in
  the initrd, glibc's charset converters, sanitizer runtimes, certificate CLIs, sqlite
  tools, `magic.mgc`, terminal/timezone/keymap data beyond the console defaults
  (`mkosi.initrd.conf/mkosi.conf`).
- **The path is chosen at boot** by `LoaderDevicePartUUID` (`mkosi.initrd.conf/mkosi.extra/`):
  - set (systemd-boot started the UKI from a partition): `usb-bootdev.service` +
    `/usr/local/lib/safespace/usb-bootdev`: authorizes the USB path to the stick (see ["USB
    lockdown"](INTEGRITY.md#usb-lockdown)), waits for the data and hash partitions of the chosen combination's layers by
    the UUIDs derived from their root hashes, sets the stick read-only, opens each layer with
    its signed root hash (`--panic-on-corruption`) and stacks them at `/sysroot` (`stack`).
  - not set (the firmware loaded the UKI over the network): `20-netboot.network` (DHCP on
    physical ethernet) and `netroot.service` + `/usr/local/lib/safespace/netroot`, which
    waits for DHCP, checks the server's `roothash-<layer>` of each layer, downloads
    `root-<layer>.verity` and `root-<layer>.img` of the chosen combination's layers into a
    tmpfs under `/run/netroot` (checking `MemAvailable` first), and opens and stacks them the
    same way. The tmpfs stays after switch-root: those files *are* the root filesystem. Several
    `safespace.netroot=` URLs are tried in order.
  - Setting the variable from outside only switches to the other path, which then finds no
    root: the machine does not boot, but cannot boot anything unverified either.
- **The combination is chosen and measured first**, before either path:
  `safespace-select.service` + `/usr/local/lib/safespace/choose` (`select`: PCR 15
  `safespace-combination:<name>`, once); both paths require it and open the chosen one. Then,
  before the network (`network-pre.target`), `safespace-identity.service` +
  `/usr/local/lib/safespace/identity` creates (first sealed boot) or releases the machine
  identity and closes PCR 15. The released machine-id is the initrd's own from then on
  (written in place into `/run/machine-id`, which PID 1 bind-mounts as `/etc/machine-id`), so
  over the network the initrd asks DHCP as the running system does: the same address
  already for the download. The identity key's public part is appended to the
  initrd by `lib/compose.sh` (`usr/local/lib/safespace/identity.pem`). See
  [Machine identity](MACHINE-IDENTITY.md#machine-identity).

### Build scripts

| Script | What it does |
|---|---|
| `mkosi.postinst` | users from `users.conf` without password (`*`) and with groups from `safespace.env`; their ssh keys into the read-only `/etc/ssh/authorized_keys/<user>`; root locked; `/home` → `/var/home`, `/root` → `/var/roothome`; sudoers check; usbguard daemon settings (block new devices, keep present ones, IPC for `wheel`); mount points `/efi`, `/var`; per group: VNC password (random per build, saved next to the image; xfce4-headless-vnc), the `docker` user group, `/opt/docker` and its fstab entry (docker); records the groups |
| `mkosi.finalize` | `resolv.conf` → systemd-resolved stub; moves the built `/var` to `/usr/share/factory/var` (caches and logs dropped); reruns `depmod` after the module filter (mkosi 27 skips it, so `modules.dep`/`modules.alias` would still name the removed drivers) and fails the build if a Wi-Fi/Bluetooth stack or nouveau is left |
| `mkosi.postoutput` | per mkosi run: prints the UKI's size and parts, warns above 85 MiB (network boot on old firmware), fails above 128 MiB, fails if it is signed by another key than the exported `db.pem` or lacks `lockdown=integrity`, and says when there is no `safespace.netroot=` URL (sticks only). The composed UKI is checked again by `compose_check` in `lib/compose.sh` |

### Files in the system (`mkosi.extra/`)

| Area | Files |
|---|---|
| Read-only system | `etc/fstab` (ESP never mounted, Docker data disk); `safespace-var-factory.service` fills `/var` from the factory copy on every boot; masked: `boot.mount`, `boot.automount`, `efi.mount`, `efi.automount`, `systemd-repart`, `systemd-boot-random-seed`, `systemd-boot-update`, all sysext/confext units |
| ssh | `sshd_config.d/10-safespace.conf` (keys only, no root, group `wheel`, keys from `/etc/ssh/authorized_keys/%u`, one ed25519 host key in `/var`); `sshd-hostkeys.service` (the machine's own if the initrd released it, else a throwaway one) + `sshd.service.d/10-hostkeys.conf` replace the masked `sshdgenkeys.service` |
| Network | `20-wired.network`: DHCP on physical ethernet only (`Kind=!*` skips Docker's veth pairs). Network boot configures the same thing once more in the initrd |
| sudo | `sudoers.d/10-wheel`: `wheel` without password |
| USB | `usbguard.service.d/10-early.conf`: usbguard starts before `sysinit.target` |
| Desktop (group `xfce4-headless-vnc`, `mkosi.profiles/xfce4-headless-vnc/mkosi.extra/`) | `tigervnc/vncserver-config-defaults` (XFCE, 1920x1080), `vncserver-config-mandatory` (`localhost` only), `20-xfce4-headless-vnc.preset` (`vncserver@:1`) |
| Docker (group `docker`, `mkosi.profiles/docker/mkosi.extra/`) | `docker/daemon.json` (`data-root=/opt/docker/engine`, overlay2, no containerd image store); `containerd/config.toml` (root in `/opt/docker/containerd`); drop-ins for docker, docker.socket and containerd (`RequiresMountsFor=`/`ConditionPathIsMountPoint=/opt/docker`); `safespace-docker-images.service` + `load-docker-images`, `20-docker.preset` (image loader; Docker itself is not enabled) |
| Services | `system-preset/10-safespace.preset`: networkd, resolved, timesyncd, sshd, nftables, usbguard, var-factory; the groups add their own preset files |
| Groups | `/usr/lib/safespace/groups`: the package groups of this image (written by `mkosi.postinst`) |
| VM guest agent | `qemu/qemu-ga.conf`: `allow-rpcs=` reporting queries and `guest-shutdown` only; the agent starts via udev only in a VM with the agent channel |
| Sealing | `safespace seal`, plus the keys `build.sh` exports (`usr/share/safespace/secureboot/`) |
| Locale | `etc/locale.gen` (en_US.UTF-8) |

### Tools around the build (not in the image)

`build.sh`, `release.sh`, `burn.sh`, `diagnose.sh`, `test-vm.sh`, `hwtest-image.sh`,
`update-snapshot.sh`, `fetch-images.sh`, `tests/run.sh`: see "What's where".

## What's where

| File | Purpose |
|---|---|
| `build.sh` | the build entry point (build host): fixes the version, puts the netboot URL on the signed command line, builds the base and every further layer once (`lib/layers.sh`, `lib/layertree.py`: the difference, the checks, the proof), keeps the parts, composes and checks the build |
| `safespace.conf`, `lib/conf.sh` | the build host's configuration, every key with its default; this host's in `safespace.local.conf` (gitignored); parsed, not sourced |
| `lib/settings.sh`, `lib/assh.conf.in` | the identity's policy checked and written into the image (`/etc/assh/assh.conf`, `/usr/local/lib/safespace/settings`: the scripts' shared constants), root and initrd |
| `lib/compose.sh` | the combinations a build holds (the first is the default); composing them into one UKI and build, and checking it |
| `release.sh` | build host: bundles a build as a release, checks it as the servers do, pushes it to the distribution servers (`RELEASE_TARGETS=`) |
| `server/` | distribution server: `setup.sh` (preparation), `safespace-netboot` (verify, status, dnsmasq config), `server.conf.example`, `systemd/` (verify path + service, `safespace-dhcp`), `nginx/safespace.conf` |
| `mkosi.profiles/docker/`, `mkosi.profiles/xfce4-headless-vnc/`, `mkosi.profiles/debug/` | the package groups: packages, files and presets of each |
| `mkosi.conf` | the image: the base packages, kernel command line, UKI, Secure Boot key, verity, compression, caches |
| `mkosi.repart/` | ESP, erofs root (verity data) and root-verity |
| `mkosi.extra/` | files of the base system: sshd, sudo, networkd, usbguard drop-in, fstab, guest agent restrictions, service presets, unit masks, volatile `/var` |
| `mkosi.initrd.conf/` | initrd configuration: unit masks, both boot paths (`usb-bootdev`, `netroot` and the initrd network config), each run only on its path |
| `mkosi.postinst` | `/home` and `/root` into `/var`, users and ssh keys, usbguard, sudoers check, mount points; per group: VNC (xfce4-headless-vnc), the docker group and data disk mount (docker); records the groups |
| `mkosi.finalize` | resolv.conf, moves the built `/var` to `/usr/share/factory/var`, `depmod` + check after the module filter |
| `mkosi.postoutput` | UKI size and signature checks, netroot URL check (see above) |
| `docker-images.txt`, `fetch-images.sh` | images to ship and their downloader |
| `users.conf.example`, `safespace.env` | users and ssh keys (copy to `users.conf`); groups and VNC settings |
| `mkosi.local.conf.example` | raw mkosi settings of this host; copy to `mkosi.local.conf` |
| `burn.sh`, `diagnose.sh` | write a stick from a build (the newest in `mkosi.output/`), a release directory, a share or a distribution server's URL; read-only check incl. signatures against `db.pem` (`--db-cert`), `veritysetup verify` of every root and which build is on it |
| `lib/` | shared shell helpers: `conf.sh` (safespace.conf), `settings.sh` (what the image is told), `repos.sh` (package source), `groups.sh` (package groups), `keys.sh` (Secure Boot keys: which set, export into the image, PCR signing key), `builds.sh` (the builds in `mkosi.output/`: their parts, list, show, diff, prune), `stick.sh` (a usb stick assembled from the parts: `burn.sh`, `test-vm.sh`), `verify.sh` (release checks, used by `release.sh` and the servers) |
| `SECURITY.md` | the hardening of the standard installation, each measure with where it is configured |
| `NETBOOT.md` | network boot in depth: trust model, what the clients need, DHCP for other servers, Secure Boot enrollment, QEMU test, old firmware, troubleshooting |
| `test-vm.sh` | optional rehearsal in QEMU: boot an image as a USB stick, or `--netboot` a released network build (DHCP + HTTP boot, no disk), optionally with enforced Secure Boot, in Setup Mode or sealed; `--work DIR` keeps a VM's files apart (several at once, `tests/vm.sh`) |
| `hwtest-image.sh` | diagnostic stick for machines that reset/hang on the real stick: systemd-boot menu that starts the UKI layer by layer (see the script header) |
| `tests/` | `run.sh`: the test suite without root (fixtures with throwaway keys in `tests/lib/`), run it after every change; `vm.sh`: the integration test (build, release, boots in QEMU, checks over ssh) |
| `AGENTS.md` | how to work on this repository: map, invariants, conventions, what needs root or hardware |
| `update-snapshot.sh` | moves the pinned package snapshot to the newest day |
