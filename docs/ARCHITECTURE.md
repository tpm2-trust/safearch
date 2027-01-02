# How safespace-arch is built and shipped

What the system is, the two boot paths one build serves, and the two roles (build host, distribution servers).

## What it is

A Secure-Boot-signed Arch Linux system for USB sticks, SD cards and network boot on x86-64
UEFI machines (no legacy BIOS), built with
[mkosi](https://github.com/systemd/mkosi) (written for mkosi 27). The system is
**read-only**: nothing is written to the boot medium at runtime. The root is protected by
dm-verity, `/var` lives in RAM, and only disks mounted at runtime are writable. A build holds
several **combinations** of **package groups** on top of the base system (Docker with its
storage on a data disk, an XFCE desktop over VNC, diagnostic tools): every group a
dm-verity protected layer, built and shipped once, a combination a chain of layers stacked
read-only; a machine boots one of them and loads only its layers.

Arch Linux only: the images, the build host and the distribution servers.

## One build, two boot paths

**One build serves both boot paths.** The same signed UKI and the same root boot from a stick
and over the network; the initrd tells them apart at boot:

| | From a USB stick / SD card | Over the network |
|---|---|---|
| How the firmware starts the UKI | systemd-boot on the stick (`\EFI\BOOT\BOOTX64.EFI`) starts it from the ESP | the firmware downloads it itself (UEFI HTTP boot, or PXE/TFTP) |
| How the initrd knows | `LoaderDevicePartUUID` is set (started from a partition) | it is not |
| Where the root comes from | `usb-bootdev`: the layers of the selected combination, each a data and a hash partition on the stick, found by the UUIDs derived from its signed root hash; the stick is set read-only at block level | `netroot`: the selected combination's layers, `root-<layer>.img` and `root-<layer>.verity`, over HTTP from `safespace.netroot=` into a tmpfs |
| Opened as | every layer through dm-verity with its signed root hash, `--panic-on-corruption`, stacked read-only at `/sysroot` (one layer: its erofs; more: overlayfs without an upper layer) | the same |
| USB devices | only the path to the stick is authorized | nothing on USB is authorized (the NIC must be PCI/PCIe) |
| Gets to the machines | `sudo ./burn.sh /dev/sdX` (on the build host, or anywhere from a distribution server) | `./release.sh` to the distribution servers |

Everything else is identical: combinations, users, hardening, volatile `/var`, Secure Boot
signature and `safespace seal`. **[NETBOOT.md](../NETBOOT.md)** is the in-depth reference for
network boot (trust model, other DHCP servers, firmware, troubleshooting);
**[AGENTS.md](../AGENTS.md)** is the guide for working on this repository.

## Two roles: build host and distribution servers

```mermaid
flowchart LR
  subgraph B["build host (has the signing keys)"]
    BS["build.sh (the whole stack)"] --> O["mkosi.output/combined_&lt;version&gt;/"]
    O --> R["release.sh --push …"]
    O --> K["burn.sh: a stick"]
  end
  R -- "rsync over ssh (upload account:<br/>share only, write only, no delete)" --> SH
  subgraph S["distribution server 1..n (no private key)"]
    SH["/srv/safespace/share/: the newest release"]
    V["safespace-netboot-verify:<br/>checks every upload, reports"]
    N["nginx: /safespace/"]
    D["safespace-dhcp: dnsmasq (optional)"]
  end
  SH --> V
  SH --- N
  N --> M["machines: UEFI HTTP / PXE boot,<br/>or burn.sh a stick from it"]
  D --> M
```

| | Build host | Distribution server |
|---|---|---|
| What it is | the one machine with the Secure Boot keys and the PCR signing key | any number of machines next to the clients; the build host can be one too |
| Holds | the checkout, keys, `mkosi.output/` (all builds), `mkosi.release/` (the last release, staged) | the share `/srv/safespace/share/`: exactly one release; the **public** `db.pem` |
| Runs | `build.sh` (root), `release.sh` (user) | `server/setup.sh` once, then only services: nginx, `safespace-netboot-verify.path`, optionally `safespace-dhcp` |
| Decides | what is released, and when; going back = releasing an older build again | nothing: it serves what it got and reports whether it is broken |
| Network | pushes out over ssh; needs no inbound access | serves HTTP (and DHCP/TFTP); accepts uploads only through the restricted upload account |

**One release per server.** A distribution server serves the newest release under fixed
names: `boot.efi` (the signed UKI), `systemd-boot.efi`, `layout.sfdisk` (the partition table
for sticks), per layer `root-<layer>.img`, `root-<layer>.verity`, `roothash-<layer>`, per
combination `manifest-<name>.json`, plus `cmdline`, `release`, `SHA256SUMS`. No disk image is stored or shipped anywhere: `burn.sh` assembles a
stick from the parts. `release.sh` replaces a release with `rsync --delay-updates`: the new
files are collected in a temp directory and renamed in one go at the end, and a download
already running finishes on the old file. There are no versions, channels or links to
maintain on the server; all machines of a server boot the same build, and **package groups
are the only difference between its combinations**.

**What a distribution server checks:** after every upload, `safespace-netboot verify` checks
the release against the public `db.pem`, which was pinned when the server was set up: the
Secure Boot signatures of `boot.efi` and `systemd-boot.efi` (`sbverify`), the root hash taken
from the UKI's signed command line, the root image block by block against it
(`veritysetup verify`), and that the partition table names root and verity by the root hash.
All of it on the served files as they are, no unpacking, no temp space. It reports (journal,
`safespace-netboot status`, a failed unit) and never changes anything. The machines check
the same things again themselves (firmware: signature; initrd: dm-verity), so a stolen upload
key can keep machines from booting, but cannot make them boot anything else.
