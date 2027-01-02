# Status, open decisions and known open points

What is tested where, and what is still open.

## Status

> **Status:** stick boot tested in QEMU (OVMF, stick on emulated USB): boots with and without
> enforced Secure Boot; dm-verity verified, stick read-only at block level; sealing with
> `safespace seal` (append and `--replace`) and booting the sealed VM. Boots on one real
> machine (Secure Boot in Setup Mode). Network boot tested end to end in QEMU and libvirt
> (OVMF, no disk attached) and on a ThinkPad T450s over PXE/TFTP (Intel AMT disabled); UEFI
> HTTP boot on real hardware is not tested yet. The single build that serves both paths is
> booted in QEMU both ways (stick, UEFI HTTP from a distribution server), sealed with
> `safespace seal` and with enforced Secure Boot; not yet on real hardware (see "Known open
> points"). Everything that runs without root is covered by `tests/run.sh`.

## Open decisions

- **ssh host keys of machines without an identity** (not sealed, no TPM, another
  combination; [Machine identity](MACHINE-IDENTITY.md#machine-identity)): generated on every boot. Options:
  1. leave it like that, and connect with `StrictHostKeyChecking`/known_hosts relaxed for this
     host;
  2. bake fixed host keys into the image (every stick and every boot has the same key, but the
     private key is readable from the unencrypted stick);
  3. keep them on the data disk when present (stable per data disk, unverified storage);
  4. ssh host certificates from your own CA (`TrustedUserCAKeys`/`@cert-authority`), so clients
     trust any host key the CA signed. That needs the CA key at build time (option 2 plus a
     certificate) or a signing service.

## Known open points

- Combinations: the selected combination is not measured into a PCR. PCR 11
  holds the UKI's signed expected values and must not be extended; a free PCR or an NvPCR
  needs its own design.

- **The single build on real hardware:** booted in QEMU from a stick and over UEFI HTTP
  (also sealed and with enforced Secure Boot), not yet on real hardware: the T450s over PXE
  (the UKI grew to ~83 MiB with the USB/SD drivers; 82 MiB was tested there) and a real
  stick. Also untested: the reboot after a release replaced while a machine boots.
- **Real hardware so far:** sticks on one machine; network boot on a ThinkPad T450s over PXE
  (Intel AMT off). UEFI HTTP boot is tested in QEMU/libvirt only. Firmware
  differs (FAT handling, UKI size for network boot, option ROMs when sealing with
  `--replace`); `hwtest-image.sh` helps to find out why a machine doesn't boot.
- **Network boot limits:** the root image (~2 GiB) is downloaded into RAM on every boot;
  the server address is part of the signed command line (moving it means rebuilding); no
  boot while the server is down. See [NETBOOT.md](../NETBOOT.md), "Known limits".
- **TPM:** old TPMs (e.g. the T450s' Intel PTT) fail the NvPCR units of systemd 262
  (`systemd-pcrnvdone` and friends); ignored, the system boots normally.
- `fetch-images.sh` is untested.
- **Distribution server:** `release.sh`, the server's checks (including manipulated,
  unsigned and foreign-signed releases, wrong partition tables), sticks assembled from a
  build, a share and a URL, the upload through rrsync, the nginx
  site, the generated dnsmasq configuration and the initrd's reaction to a replaced release
  are tested without root (`tests/run.sh`). Not yet run as root on a real server:
  `server/setup.sh` itself and the units with their sandbox under systemd.
- **YubiKey-held Secure Boot keys:** refused for now (see [Secure Boot keys](SECURE-BOOT.md#secure-boot-keys)).
- Builds from before this layout (`20261018-*`) carry a versioned root URL in their signed
  command line and cannot be served by a distribution server. Rebuild.
- **Still open from the security review:**
  - by default the UKI is signed with the build host's sbctl `db` key; a dedicated key set
    (`SBCTL_CONFIG`) is the cleaner choice;
  - the build runs as root from a folder a normal user can write to;
  - old signed images stay bootable wherever someone has a copy (a server only serves the
    newest, but an old usb stick or a copied UKI still boots on a sealed machine; builds
    from before `lockdown=integrity` boot without the lockdown).
- The data disk is unverified. Shipped images are reloaded when their ID doesn't match, but
  Docker doesn't re-check layer contents that are already on the disk.
- USB keyboards are blocked even at boot, and SD readers on USB with a vendor-specific interface
  (e.g. Realtek `rtsx_usb`) aren't authorized.
