# Machine identity

The TPM-held ssh host key, its CA and the stable machine-id of a sealed machine.

## Machine identity

A sealed machine with a TPM 2.0 gets an identity of its own: its **ssh host key** is made in
the TPM at every boot and certified by the machine's **CA**, a key in the TPM - and its
machine-id stays the same across reboots and updates. Both are made by the initrd at the
first boot with Secure Boot on, at once, without a step and without a PIN, for the
combination that boots. The host key is [aSSH](../assh/README.md)'s (the submodule `assh/`):
`assh-agent.service`, configured by `/etc/assh/assh.conf`, lends it to sshd. Clients trust the
CA, once (`safespace` shows the line):

```
@cert-authority host.example,192.0.2.10 ssh-rsa AAAA...   # in ~/.ssh/known_hosts
```

- **Updates** keep the identity with nothing to do: the CA certifies (slot 1, purple: slot 0
  also reads PCR 4, the loader and the UKI as at the creation) while Secure Boot and the
  combination are as at the creation and the UKI is one the build host signed - a new build
  carries its own signature. A new identity brings slot 0 back. `sudo safespace update` on a
  network-booted machine checks the server's newer release (signed by the db key) and
  reboots into it.
- **A firmware update or a new option ROM** leaves slot 0: the CA still certifies through
  slot 1 (Secure Boot and the combination), shown purple.
- **Another combination** boots normally, with aSSH's temporary host key (made in the TPM,
  not certified, its fingerprint in the journal) and a throwaway machine-id: clients that
  trust only the CA refuse it.
- **Nothing approves another state**: the CA's authority existed for the creation alone. A
  new identity - for another combination, after a firmware update, after a cleared TPM - is
  `sudo safespace identity clear` and a boot; the clients need the new line. `sudo safespace
  select NAME` asks on a terminal whether to clear it too (default no).

| Command (on the machine) | Does |
|---|---|
| `safespace` | the overview: the combinations, Secure Boot, the TPM's bank, the identity with its `@cert-authority` line, this boot's host key (also on the console before the login) |
| `safespace identity` | the machine-id, the CA with its slots and the `@cert-authority` line, this boot's host key: certified through which slot, or temporary, and in full (`host key: ssh-rsa AAAA…`, what ssh shows whoever connects without the CA's line) |
| `sudo safespace select NAME` | NAME from the next boot on; another combination than the booted one, with an identity, asks whether to clear it (`--clear-identity`, `--keep-identity` answer it; without a terminal it stays) |
| `sudo safespace identity clear` | removes the identity (YES): the CA, the machine-id; the next boot with Secure Boot on makes a new one, with a new `@cert-authority` line. SHA-1 stays |
| `sudo safespace tpm sha1 on\|off` | allows SHA-1 on a TPM whose firmware activates no SHA-256 PCR bank (T450s), or forbids it again: the identity uses it from the next boot, only while it is on. Elsewhere it changes nothing ([SECURITY.md](../SECURITY.md#the-sha-1-bank)) |
| `sudo safespace update` | a network-booted machine: the server's `release` checked against the image's `db.pem`, a newer version with the booted combination required, then reboot |

**What a boot's identity is**, shown, never decided by: after a login, a line in the
identity's colour, and the prompt `pix@safespace[containers]:~$` with the hostname in it -
green certified through slot 0, purple through slot 1 (the firmware or an option ROM
changed, or the UKI is not the build's: check), yellow sealed but no identity yet (the next
boot makes it), red not sealed, or a temporary or throwaway key
(`/etc/profile.d/safespace-status.sh`, from aSSH's `/run/assh/status`; the state is decided
in `/usr/local/lib/safespace/state.sh`, for `safespace` alike). The console shows the
overview before the login, the host key in full with it. The overview is in the same
colours, on a terminal and on the console: this boot and its host key in the identity's,
each other line green where it holds, yellow where it waits or is weaker (no identity yet,
SHA-1, a throwaway machine-id), red where it is missing (`NO_COLOR` switches them off). A client sees the
slot in the certificate's key ID (`ssh -v`: `ID "safespace slot=0 pcrs=0,2,7
signed=11"`). Whatever must rely on the state checks it itself (an unlock the TPM binds).

The CA's file is the EFI variable `SAFEasshCA`, the machine-id's `SAFEmachineID` (nothing
secret in either: the CA's key never leaves the TPM, the TPM checks every approval, the
machine-id is sealed to the TPM). Machines without a TPM 2.0, and any boot where aSSH can't
start, get a throwaway ed25519 host key (new on every boot): ssh stays reachable, and the
console says `ssh host key: THROWAWAY (...)` with the reason (`journalctl -b -u assh-agent`).
Details, measures and tests: [SECURITY.md](../SECURITY.md#machine-identity).

### Trying it by hand (QEMU, or a T450s)

In QEMU, with a stick image of a build (`tests/vm.sh` makes one; `./burn.sh` for a real stick):

```bash
./test-vm.sh --setup-mode --tpm --ssh 2222   # sudo safespace seal, power off
./test-vm.sh --sealed --tpm --ssh 2222       # the first sealed boot makes the identity
ssh -p 2222 you@127.0.0.1 safespace          # the @cert-authority line
#   put it into ~/.ssh/known_hosts as "@cert-authority [127.0.0.1]:2222 ssh-rsa AAAA..."
#   ssh -o StrictHostKeyChecking=yes -p 2222 you@127.0.0.1   (this boot is certified already)
```

A TPM like the T450s's, with the SHA-1 bank only: `--tpm-banks sha1` instead of `--tpm` (on
a new work directory); `sudo safespace tpm sha1 on` and a reboot, which makes the identity.

On a T450s: the security chip must be a TPM 2.0 (booted, `ls /dev/tpmrm0`; if not, look at
the firmware setup's security chip settings), seal with the stick (`sudo safespace seal` in
Setup Mode, then Secure Boot on), boot it sealed. Its firmware activates the TPM's SHA-1 bank
only (`safespace`: "PCR bank: none ..."): `sudo safespace tpm sha1 on` and a reboot, which makes
the identity. Check: `safespace` says "certified by the CA through slot 0", the login is green,
and a client with only the `@cert-authority` line logs in. Then: another combination
(`safespace select NAME --once`) is refused by that client; an update keeps the login.
