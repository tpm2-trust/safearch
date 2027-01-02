# safearch (safespace-arch)

safearch builds a **read-only Arch Linux system that can prove it has not been tampered
with**. You build it once on your own machine, sign it with your own Secure Boot keys, and
boot it on x86-64 UEFI machines from a USB stick, an SD card or over the network. Nothing is
ever written to the boot medium; the running system lives in RAM and is gone after a reboot.

It is for people who run a fleet of machines (lab, office, kiosk, remote workstations) and
want every boot to start from exactly the image they built - no drift, no local changes, no
unsigned code.

Terms used below:

- **Secure Boot**: the UEFI firmware only starts programs signed by keys it has enrolled.
  "Sealing" a machine enrolls *your* keys.
- **UKI** (unified kernel image): kernel, initrd and kernel command line in one signed file.
- **dm-verity**: the kernel checks every block it reads against a hash tree; the tree's root
  hash is in the signed command line, so any changed byte is refused.
- **TPM**: the security chip in the machine; here it holds the machine's ssh identity.

## How it fits

safearch is one part of [tpm2-trust](https://github.com/tpm2-trust). Its machines get their
ssh host identity from [aSSH](https://github.com/tpm2-trust/assh) (a submodule, `assh/`):
the host key is made in the TPM at every boot and certified by a CA that also lives in the
TPM, so clients trust one `@cert-authority` line instead of a host key per machine.

```mermaid
flowchart LR
  B["build host<br/>(your signing keys)<br/>sudo ./build.sh"] -->|"./release.sh"| S["distribution server(s)<br/>nginx, checks every upload"]
  B -->|"sudo ./burn.sh"| K["USB stick / SD card"]
  S -->|"UEFI HTTP / PXE boot"| M["machines"]
  K --> M
```

One build holds several **combinations** of package groups (plain base, base + Docker,
base + diagnostic tools, optionally an XFCE desktop over VNC); a machine boots one of them.

## Status

Tested in QEMU (stick and network boot, sealing, enforced Secure Boot, the TPM identity on
a software TPM) and on two real machines (stick boot on one, network boot over PXE on a
ThinkPad T450s). UEFI HTTP boot on real hardware and the single build for both paths on real
hardware are not tested yet. Details and the open points: [docs/STATUS.md](docs/STATUS.md).

## Requirements

- **Build host:** an Arch Linux machine (not a container: the build needs loop devices and
  root), written for mkosi 27.
- **Distribution server** (only for network boot): any Arch Linux machine next to the
  clients; the build host can be one too.
- **Machines:** x86-64 with UEFI (no legacy BIOS). Secure Boot in Setup Mode to seal them;
  a TPM 2.0 for the machine identity.

Arch Linux only, everywhere.

## Quick start

On the build host:

```sh
git clone https://github.com/tpm2-trust/safearch.git && cd safearch
git submodule update --init --recursive   # aSSH and its own submodules
sudo pacman -S --needed mkosi systemd-ukify sbctl efitools sbsigntools dosfstools mtools erofs-utils zstd cpio rsync skopeo go
cp users.conf.example users.conf      # your users and their ssh public keys
sudo sbctl create-keys                # Secure Boot keys, once (or a dedicated set: docs/SECURE-BOOT.md)
tests/run.sh                          # check the checkout, no root, a few seconds
sudo ./build.sh                       # the whole stack -> mkosi.output/combined_<time>/
./build.sh list
sudo ./burn.sh /dev/sdX               # write the newest build onto a stick
```

On the machine: in the firmware setup choose UEFI only and "Reset to Setup Mode", boot the
stick, log in with a key from `users.conf`, then:

```sh
sudo safespace seal                   # enrolls the keys the image is signed with; reboot
safespace                             # overview: combinations, Secure Boot, TPM, identity
```

Compare the fingerprints `safespace seal` shows with those `build.sh` printed before you
answer YES. For network boot (distribution server, DNS, DHCP) follow
[docs/DEPLOY.md](docs/DEPLOY.md).

## Security notes

- **Secure Boot on and a firmware password on every machine.** Without Secure Boot any
  command line, and with it any root, can be passed in.
- **The `db` signing key decides everything:** whoever has it can sign a manipulated image.
  Prefer a dedicated key set over the host's sbctl keys ([docs/SECURE-BOOT.md](docs/SECURE-BOOT.md)).
- `safespace seal --replace` enrolls only your keys; option ROMs of GPUs, NICs or RAID
  controllers signed by Microsoft then no longer load. The default appends.
- Old signed images stay bootable wherever someone has a copy.
- The hardening, measure by measure: [SECURITY.md](SECURITY.md); how the protection works:
  [docs/INTEGRITY.md](docs/INTEGRITY.md).

## Documentation

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) - what the system is, the two boot paths, build host and distribution servers
- [docs/DEPLOY.md](docs/DEPLOY.md) - deploy from scratch, step by step, and how to check it
- [docs/USAGE.md](docs/USAGE.md) - everyday tasks in one table; CPUs, disk, RAM and caches
- [docs/COMBINATIONS.md](docs/COMBINATIONS.md) - package groups, combinations, layers, choosing what a machine boots
- [docs/CONFIGURATION.md](docs/CONFIGURATION.md) - `safespace.conf`, the identity's policy, package snapshot and mirror
- [docs/BUILD-HOST.md](docs/BUILD-HOST.md) - builds, their directories and caches, releasing and going back
- [docs/DISTRIBUTION-SERVER.md](docs/DISTRIBUTION-SERVER.md) - server setup, services, sticks from a server, DNS, DHCP
- [docs/SECURE-BOOT.md](docs/SECURE-BOOT.md) - Secure Boot keys (incl. YubiKey status) and sealing a machine
- [docs/MACHINE-IDENTITY.md](docs/MACHINE-IDENTITY.md) - the TPM-held ssh host key, its CA and the machine-id
- [docs/INTEGRITY.md](docs/INTEGRITY.md) - read-only medium, dm-verity and Secure Boot, USB lockdown, living with a volatile system
- [docs/DOCKER.md](docs/DOCKER.md) - the `docker` group, its data disk, shipped images
- [docs/VM.md](docs/VM.md) - a netbooting VM in plain QEMU or libvirt / virt-manager
- [docs/TESTING.md](docs/TESTING.md) - the integration test `tests/vm.sh`
- [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) - a machine that resets instead of booting
- [docs/INTERNALS.md](docs/INTERNALS.md) - what differs from a plain mkosi build; which file does what
- [docs/STATUS.md](docs/STATUS.md) - what is tested, open decisions, known open points
- [NETBOOT.md](NETBOOT.md) - network boot in depth: trust model, other DHCP servers, firmware
- [SECURITY.md](SECURITY.md) - the hardening of the standard installation
- [AGENTS.md](AGENTS.md) - how to work on this repository

Sections of the former long README, for references that still name them: "Two roles" ->
ARCHITECTURE; "Deploy from scratch" (the build host's tools), "Check it" -> DEPLOY; "Package
groups", "Combinations" -> COMBINATIONS; "Secure Boot keys", "Sealing a machine" ->
SECURE-BOOT; "Machine identity" -> MACHINE-IDENTITY; "Build host" -> BUILD-HOST;
"Distribution server", "DNS", "DHCP" -> DISTRIBUTION-SERVER; "Integration test" -> TESTING;
"A netbooting VM" -> VM; "The boot medium is never written to", "How the integrity
protection works", "USB lockdown", "Living with a read-only, volatile system" -> INTEGRITY;
"Docker" -> DOCKER; "What differs from a plain mkosi build", "What's where" -> INTERNALS;
"Everyday use" -> USAGE; "The configuration", "Package source" -> CONFIGURATION;
"Troubleshooting" -> TROUBLESHOOTING; "Open decisions", "Known open points" -> STATUS.

## Testing and contributing

`tests/run.sh` (no root) after every change; `tests/vm.sh` for the whole chain in QEMU
([docs/TESTING.md](docs/TESTING.md)). Conventions and what needs root or hardware:
[AGENTS.md](AGENTS.md).

## License

This repository has no license file yet.
