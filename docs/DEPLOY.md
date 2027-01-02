# Deploy from scratch

Step by step from an empty build host to the first sealed machine, and how to check it.

## Deploy from scratch

### 1. Build host

An Arch Linux machine (not a container: the build needs loop devices and root).

```sh
git clone <this repository> safearch && cd safearch
sudo pacman -S --needed mkosi systemd-ukify sbctl efitools sbsigntools dosfstools mtools erofs-utils zstd cpio rsync skopeo go
cp users.conf.example users.conf             # your users and their ssh public keys
cat >safespace.local.conf <<'END'            # this host's choices; every key: safespace.conf
NETROOT_URL=http://<distribution server>/safespace/
RELEASE_TARGETS="safespace@<distribution server>"
END
```

Everything a build can be told is in **one file**, [`safespace.conf`](../safespace.conf): the
combinations, the users file, the package source, the netroot URLs, the release targets,
the Secure Boot keys and the machine identity's policy (PCRs, key types). This host's
choices go into `safespace.local.conf` (gitignored); see
[The configuration](CONFIGURATION.md#the-configuration-safespaceconf).

Secure Boot keys, once — the host's sbctl, or a key set of its own for safespace
(see [Secure Boot keys](SECURE-BOOT.md#secure-boot-keys)):

```sh
sudo sbctl create-keys                       # the host's sbctl: /var/lib/sbctl
```

The upload key for the distribution servers, once:

```sh
ssh-keygen -t ed25519 -f ~/.ssh/safespace-release -C "safespace release $(uname -n)"
printf 'Host <distribution server>\n    IdentityFile ~/.ssh/safespace-release\n' >>~/.ssh/config
```

Check the checkout (no root needed, a few seconds):

```sh
tests/run.sh
```

### 2. First build

```sh
sudo ./build.sh                                # the whole stack -> mkosi.output/combined_<time>/
./build.sh list
```

The first build also exports the public Secure Boot keys into the checkout:
`mkosi.extra/usr/share/safespace/secureboot/db.pem` is what the distribution servers need.
A stick right away: `sudo ./burn.sh /dev/sdX`.

### 3. Distribution server

An Arch Linux machine next to the clients (or the build host itself). Copy `db.pem` and
`~/.ssh/safespace-release.pub` from the build host to it, then:

```sh
git clone <this repository> safearch && cd safearch
cp server/server.conf.example server/server.conf       # set SERVER_URL=, DHCP_MODE= (see below)
sudo server/setup.sh --db-cert db.pem --upload-key safespace-release.pub
```

Back on the build host:

```sh
./release.sh                                            # the newest build, to RELEASE_TARGETS
```

On the distribution server:

```sh
safespace-netboot status                                # <build>, ..., ok, checked ...
curl -I http://localhost/safespace/boot.efi             # 200 + Content-Length
```

### 4. Tell the machines where to boot from, once

- **DNS** for the name in `NETROOT_URL`, if it is a name: [DNS](DISTRIBUTION-SERVER.md#dns).
- **DHCP** options 60/67 for UEFI HTTP boot, or `DHCP_MODE=proxy` on the server for PXE:
  [DHCP](DISTRIBUTION-SERVER.md#dhcp-tell-the-machines-what-to-boot).

### 5. The first machine

Firmware setup: UEFI only, network stack and HTTP boot on, Secure Boot in Setup Mode
("Reset to Setup Mode"). Boot it from the network (boot menu → "UEFI HTTPv4") or from a stick,
log in with an ssh key from `users.conf`, then:

```sh
sudo safespace seal          # enrolls the keys the image is signed with; then reboot
```

From then on it boots only images signed with your keys. Details:
[Sealing a machine](SECURE-BOOT.md#sealing-a-machine-to-these-keys),
[NETBOOT.md, "Boot a real machine"](../NETBOOT.md#boot-a-real-machine).

A stick from anywhere with a checkout: `sudo ./burn.sh http://<server>/safespace/ /dev/sdX`.

## Check it

```sh
curl -I http://arch.boot.internal/safespace/boot.efi    # 200 + Content-Length
./test-vm.sh --netboot --url http://10.0.0.1/safespace/boot.efi --ssh 2222   # optional: QEMU over the network
./test-vm.sh --ssh 2222                                  # optional: QEMU from a stick (the newest build)
```

`test-vm.sh --netboot --url` boots the released build in QEMU by pure UEFI HTTP boot from the
real server (through QEMU's NAT, names resolved by the host), as a machine on the LAN would.
Without `--netboot`, it assembles a stick image from a build (as `burn.sh` writes a stick)
and boots it on emulated USB.

Without `--url` the network rehearsal serves `mkosi.release/` and needs an image built for the
VM's view of the host (`sudo ./build.sh --url http://10.0.2.2:8000/`) — see
[NETBOOT.md](../NETBOOT.md#optional-rehearse-it-in-qemu-first). On a booted machine:
`journalctl -b -g 'netroot|usb-bootdev'`, `findmnt /`, `veritysetup status root`.
