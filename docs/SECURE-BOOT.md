# Secure Boot keys and sealing

Which keys sign the images, how they are exported, and how a machine is sealed to them.

## Secure Boot keys

Every image is signed. `build.sh` finds the keys through **sbctl**, as a key set of PK, KEK
and db (`<keydir>/<K>/<K>.{key,pem}`) plus its GUID file:

| | Setting | Create it |
|---|---|---|
| the host's sbctl (default) | `SecureBootKey=/var/lib/sbctl/keys/db/db.key` in `mkosi.conf` | `sudo sbctl create-keys` |
| a dedicated key set for safespace | `SBCTL_CONFIG=/var/lib/safespace/sbctl/sbctl.conf` in `safespace.local.conf` | see below |

A dedicated set keeps the safespace keys apart from the ones that sign the build host's own
boot chain, and can be rotated on its own:

```sh
sudo install -d -m 0700 /var/lib/safespace/sbctl
printf 'keydir: /var/lib/safespace/sbctl/keys\nguid: /var/lib/safespace/sbctl/GUID\n' | sudo tee /var/lib/safespace/sbctl/sbctl.conf
sudo sbctl --config /var/lib/safespace/sbctl/sbctl.conf create-keys
echo 'SBCTL_CONFIG=/var/lib/safespace/sbctl/sbctl.conf' >>safespace.local.conf
```

`build.sh` then signs the UKI and systemd-boot with that set's db key, and **exports the
public part into every image** (`mkosi.extra/usr/share/safespace/secureboot/`, gitignored):
the PK, KEK and db certificates, the GUID, and the signed updates `safespace seal` writes into
the firmware — `PK.auth`, `KEK.auth`, `db.auth` (replace) and `KEK-append.auth`,
`db-append.auth` (append; signed with `APPEND_WRITE`). The private keys are only used to sign
those (PK signs PK and KEK, KEK signs db) and never leave the key directory.
`mkosi.postoutput` fails the build if anything else is in the export, if a file contains a
private key, or if the UKI is signed by another key than the exported `db.pem`. After
rotating keys, the next build ships the new ones; the servers need the new `db.pem`
(`server/setup.sh --db-cert … --replace-db-cert`).

**YubiKey:** sbctl can keep keys on a YubiKey (`sbctl create-keys --db-keytype yubikey`, also
`--kek-keytype`, `--pk-keytype`). `build.sh` refuses such a key set for now, because nothing
here has been tested with one. The way to add it: mkosi signs the UKI through PKCS#11
(`SecureBootKeySource=provider:pkcs11`, `SecureBootKey=pkcs11:…`), and efitools signs the
`.auth` updates through an OpenSSL engine (`sign-efi-sig-list -e pkcs11 -k 'pkcs11:…'`).
sbctl's own `enroll-keys --export auth` is no substitute: its `--append` export is signed for
replacement, not for `APPEND_WRITE` (`tests/run.sh keys` has the checker).

## Sealing a machine to these keys

The stick can enroll its own Secure Boot keys on a machine, so that the machine afterwards
only boots binaries signed with them (the "seal").

**On the build host: nothing extra.** Every image is signed, so every image carries the
public half of the keys it is signed with; `build.sh` exports them on every build (usb and
network alike), see [Secure Boot keys](#secure-boot-keys).

**On the machine:**

1. Firmware setup: "Reset to Setup Mode" or "Clear Secure Boot keys". Boot the stick (Secure
   Boot can't be enforced without keys, so it boots).
2. `sudo safespace seal`: shows what's enrolled now and what will be enrolled - each
   certificate with its SHA-256 fingerprint -, asks for YES, writes db, KEK and finally PK
   (writing PK ends Setup Mode). **Compare the fingerprints with those `build.sh` printed
   at the end of the build before you answer.** A machine in Setup Mode boots any stick,
   and a stick enrolls the keys it carries: nothing else tells a stick of yours from one
   that came from another server or was changed on the way (`burn.sh` writes what it is
   given; the build is what establishes the trust). A subject line can be copied, a
   fingerprint cannot.
3. Reboot, check that Secure Boot is enabled in the firmware setup, and set a firmware
   password.

By default our KEK and db are **added** to whatever the firmware still has, so Microsoft or
vendor certificates stay if present. Option ROMs of GPUs, NICs or RAID controllers are usually
signed by Microsoft, and without that certificate in db they don't load: no picture in the
firmware setup, or a machine that doesn't boot. `safespace seal --replace` enrolls **only**
our keys. Use it only on machines without such devices, e.g. integrated graphics only.

Try it in a VM: `./test-vm.sh --setup-mode --ssh 2222`, log in, `sudo safespace seal`, power
off, then `./test-vm.sh --sealed`.

A netbooted machine can seal itself the same way: boot it in Setup Mode (no keys, so the
unverified UKI loads), run `sudo safespace seal`, reboot — from then on the firmware
verifies the downloaded UKI against your `db`. See
[NETBOOT.md](../NETBOOT.md#secure-boot-on-the-clients).
