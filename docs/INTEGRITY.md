# Integrity: read-only, verified, locked down

Why the boot medium is never written to, how dm-verity and Secure Boot protect the root, the USB lockdown, and what living with a volatile system means.

## The boot medium is never written to

| Layer | How |
|---|---|
| Partitions | only ESP, root and root-verity on a stick; over the network no partitions at all on the machine |
| Root (`/usr` and `/etc`) | erofs (read-only filesystem) on dm-verity. The root hash is part of the signed kernel command line, so any changed block fails to read |
| `/var` | tmpfs (`systemd.volatile=state`), filled on every boot from the verified copy in `/usr/share/factory/var` (`safespace-var-factory.service`). Everything written there is gone after reboot |
| ESP | never mounted (`efi`/`boot` mounts masked); no `loader/random-seed` on it, so systemd-boot writes nothing; `systemd-boot-update`, `systemd-boot-random-seed` and systemd-repart are masked |
| Block level | from a stick: after finding root, the initrd step `usb-bootdev` runs `blockdev --setro` on the medium and all its partitions, so the kernel refuses writes to it, even from root. Over the network: the root image is a read-only loop device over a tmpfs file |

Writable storage exists only on disks mounted at runtime, such as the Docker data disk.

Partitions of the `usb` image (what `burn.sh` writes):

| # | Partition | Content |
|---|---|---|
| 1 | ESP, 512 MiB, FAT | signed systemd-boot `\EFI\BOOT\BOOTX64.EFI`, signed UKI `\EFI\Linux\*.efi` |
| 2, 4, … | `root-<layer>`, erofs (zstd), one per layer | the base: `/usr`, `/etc`, factory `/var`; a further layer: what its group adds or changes (e.g. docker, shipped Docker images) |
| 3, 5, … | `root-<layer>-verity` | dm-verity hash tree of the partition before it |

The base's mkosi run lays out ESP, root, verity (`mkosi.repart/`); `lib/compose.sh` writes the
stick's table with one pair per layer. Over the network the same pairs are published as
separate files (`root-<layer>.img`, `root-<layer>.verity`) and the UKI is served on its own. See
[NETBOOT.md](../NETBOOT.md).

## How the integrity protection works

dm-verity itself uses **no keys**. It's a sha256 hash tree over a layer, and its only anchor
of trust is the **root hash**. That hash (one per layer, `safespace.layer.<layer>=`) sits in
the kernel command line inside the UKI, with every combination's chain of layers
(`safespace.root.<name>=`), and
the UKI is signed with your sbctl **`db` key**. So everything rests on the Secure Boot
signature:

1. Firmware checks the signatures of systemd-boot and, through it, of the UKI against the
   `db` certificate enrolled in it (PK and KEK only control changes to `db`; the build only
   uses `db.key`).
2. The command line is part of the signed file. Under Secure Boot, systemd-stub ignores any
   command line passed from outside.
3. The initrd (also signed) picks the combination and reads its layers and their hashes from
   the command line (an EFI variable can only name a combination, never supply a hash or a
   layer). usb: it finds each layer's data and hash partitions by the UUIDs derived from its
   hash. network: it downloads `root-<layer>.img` and `root-<layer>.verity` from the URL on
   the signed command line and opens them with that hash. Either way each layer is a dm-verity
   device, and a wrong or manipulated layer is rejected before anything is mounted.
4. The layers are stacked read-only at `/sysroot`: one layer is its erofs, more are overlayfs
   without an upper layer (`ro,metacopy=off,redirect_dir=off,index=off`) - every file comes
   from a verified layer, nothing is writable, the build proved the stack equal to the
   combination built in full.
5. The kernel checks every block read from a layer against its tree. A mismatch stops the
   system (`panic-on-corruption`).

The ESP itself isn't covered by dm-verity, and systemd-stub reads more than the UKI from it.
Those paths are closed on the signed command line:

| ESP content | Protection |
|---|---|
| add-ons (`*.addon.efi`) | only loaded if signed by a key in `db` |
| credentials (`*.cred`) | `systemd.credentials_boot_policy=strict`: no null-key credentials (the default would accept them on machines without TPM2) |
| extension images (`*.sysext.raw`, `*.confext.raw`) | `systemd.sysext=0`, `systemd.confext=0` and `rd.` variants; the units are also masked in the initrd and on the system |

`diagnose.sh` checks all of this on a burned stick, including that the ESP holds nothing but
systemd-boot and the UKI (`--db-cert`: signatures against the db certificate). For released
images, `release.sh` and every distribution server's check do the equivalent
(signature against `db.pem`, root hashes from the signed command line, `veritysetup verify`
over every root image; `lib/verify.sh`).

**Preconditions:** Secure Boot on and a firmware password on every machine. Without Secure Boot,
any command line (and with it any root hash) can be passed in. The `db` key decides
everything: whoever has it can sign a UKI for a manipulated root.

## USB lockdown

- `usbcore.authorized_default=0`: the kernel authorizes no USB device, on both boot paths.
- From a stick: in the initrd, `usb-bootdev` authorizes hubs and mass-storage interfaces,
  waits up to 30 s for the root partition (UUID derived from the selected root hash), revokes every USB
  device not on the path to it, and marks the medium read-only. A second stick posing as
  root is rejected by dm-verity.
- Over the network: nothing authorizes anything, because nothing is needed from USB — every
  USB device stays unauthorized until usbguard is told otherwise
  (`sudo usbguard allow-device …`), and a USB NIC cannot be used for booting.
- After boot, usbguard blocks every new device. Log: `journalctl -b -g 'usb-bootdev|netroot'`.

## Living with a read-only, volatile system

| Topic | Behaviour |
|---|---|
| Configuration (`/etc`) | baked into the image; change `mkosi.extra/` or `mkosi.postinst` and rebuild |
| Users, ssh keys | created at build from `users.conf`; keys in the verified `/etc/ssh/authorized_keys/<user>` |
| Home directories | `/home` → `/var/home` in RAM, reset to the image's state on every boot (including XFCE settings) |
| **ssh host key** | ed25519 only. Sealed machine with TPM, in its combination: **the machine's own**, released by the TPM ([Machine identity](MACHINE-IDENTITY.md#machine-identity)); otherwise **new on every boot** (`/var` is RAM), so clients warn "host key changed" after each reboot |
| Logs | journal in RAM only, gone after reboot |
| machine-id | like the host key: the machine's own in its combination, otherwise new on every boot |
| Packages | no `pacman` on the running system; add to `Packages=` and rebuild |
| usbguard | only temporary `allow-device`; permanent rules go into the image |
| System extensions | `systemd-sysext`/`confext` stay disabled |
| RAM | `/var` (homes, logs, factory content) uses RAM; the factory part is small (users' homes, package database). A network-booted machine also keeps the whole root image (~2 GiB) in RAM |
