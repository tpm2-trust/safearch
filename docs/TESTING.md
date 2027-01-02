# Integration test

`tests/vm.sh`: the whole chain in QEMU, unattended. The suite without root is `tests/run.sh`.

## Integration test

`tests/vm.sh` runs the whole chain unattended, without a window, and **self-contained**: it
builds a test image with a throwaway user, releases it into a share of its own, checks it as
a distribution server does, boots it in QEMU from a stick and over the network, seals it,
boots with enforced Secure Boot, and checks each boot over ssh (in every boot also: kernel
lockdown, and none of what the roots leave out: Wi-Fi/Bluetooth/NVIDIA drivers and firmware,
firmware packages but the selected ones (both microcode packages present), headers, docs, man
pages, locales but en_US), and the machine identity on a software TPM. It touches no real
user, key, build or server. Exit 0 only if every step passed. The test build has combinations
of its own, `tests/vm.safespace.conf` (`build.sh --config`, on top of `safespace.conf`):
`root` (base) and `containers` (base, docker), few to keep it fast and independent of what
is built for real; the step `identity-policy` builds once more with `tests/vm.policy.conf` on
top (another identity policy).

```sh
tests/vm.sh                          # build the whole stack, release, all steps
tests/vm.sh --no-build stick net     # the last test build, two steps only
tests/vm.sh --no-build --jobs 2      # at most two VMs at a time
```

| Step | What | Checked |
|---|---|---|
| `release`, `server-verify`, `initrd-firmware` (always) | `release.sh` into the test's share, then `server/safespace-netboot verify` on it; the UKI's initrd | the checks a distribution server makes; the initrd carries the Realtek NIC firmware (`rtl_nic/`) |
| `stick` | a stick assembled from the release (`lib/stick.sh`, as `burn.sh` writes it) | the first combination by its name, `usb-bootdev` opened the root, `netroot` did not run, `LoaderDevicePartUUID` set, the stick read-only, root `verified`, `running`, no failed units |
| `net` | UEFI HTTP boot of the share | `netroot` opened the root, no `usb-bootdev`, no `LoaderDevicePartUUID`, `verified`, `running` |
| `seal` | Setup Mode → `safespace seal` → the sealed firmware | Secure Boot `enabled (user)`, `verified`, `running` |
| `net-sb` | network boot with enforced Secure Boot | Secure Boot enabled, `verified`, `running` |
| `select` | on the sealed firmware, one VM, one boot after the other: no selection, `safespace select <second>`, `once <first>`, the second again (persistent), `clear`, the first again. Side by side, every further combination in a VM of its own: `SafespaceSelectOnce=<name>` written into a copy of the sealed variables (`virt-fw-vars`) | the booted combination's name (the initrd's choice, `/usr/lib/safespace/combination`, `PRETTY_NAME`, the login banner) and groups (`/usr/lib/safespace/groups`; the docker command exactly with the docker group); a preset `SafespaceSelectOnce` deleted by the initrd; a `SafespaceSelect` the build does not have: the first boots, `safespace select` says so, no identity made; `debug` has exactly the default's setuid/setgid files, file capabilities and enabled units; each Secure Boot enabled and `verified` |
| `identity` | on a TPM of its own (swtpm, `test-vm.sh --tpm`) and a copy of the sealed firmware, the first two boots first, then each further case side by side on a copy of their TPM and variables, with a client that trusts only the CA (`@cert-authority`, `StrictHostKeyChecking yes`): the first sealed boot, the default again, `containers` once, over the network, an option ROM more (PCR 2), another db certificate (PCR 7), the stick of a second build (B, built while A boots), `safespace identity clear`, the agent failing; beside them a new TPM with the SHA-1 bank only (`--tpm-banks sha1`); last `safespace update` on a network boot (B into the share) | first boot: the initrd makes the machine-id and the CA at once, certified through slot 0 in the same boot; the default again: slot 0, the same machine-id, an agent restart gets no certificate (window closed; sshd restarts with it, the first state is kept), its root can't unseal the machine-id (also not after extending PCR 15); `containers`: temporary key, nothing released; network, PCR 2: slot 1; PCR 7: temporary; build B: slot 0 with no step, the same CA and machine-id; identity clear: the next boot a new CA (the old line refused) and machine-id; the agent failing: the throwaway key, the reason on the console; SHA-1 only: without `safespace tpm sha1 on` nothing made, with it the identity on SHA-1, after `tpm sha1 off` neither; `safespace update`: up to date, then B checked and booted, slot 0, the same CA and machine-id; build C (`tests/vm.policy.conf`: one slot `0,7,15+11`, `KEY_TYPES=p256`) on a new TPM: the identity made under that policy - certified through that slot, an ECDSA CA and host key, `safespace identity` names the policy ([Machine identity](MACHINE-IDENTITY.md#machine-identity)) |

**Kept apart from everything real**, in `mkosi.test/vm/` (gitignored): the test user
`tester` and its key (created on the first run, used for nothing else), the test builds
(`build.sh --config tests/vm.safespace.conf --output-root mkosi.test/vm/builds`; the newest is
kept; `./build.sh list` and `./release.sh` never see them, and `release.sh --builds` never
pushes to `RELEASE_TARGETS`, so a build with the test key cannot reach a real server by
accident), and one directory per run with the share and the
logs. The test build loads its root from `http://10.0.2.2:8790/` (QEMU's view of the build
host), where one HTTP server serves the share to every network boot.

**Boots side by side:** `stick`, `net`, `net-sb` and `seal` start together, `select` once
`seal` has sealed the firmware; at most `--jobs N` VMs at a time (default: as many as the
available RAM allows for a network boot of the largest root, i.e. root + 2.5 GiB each, at
most 4). Each step's VMs have their own files (`test-vm.sh --work`: firmware variables,
serial log, guest-agent socket) in `run-<time>/w/<step>/`; the report lists the results in
step order.

**Prerequisites**, all checked before anything starts (the script lists what is missing and
exits with 2):

- `qemu-desktop`, `edk2-ovmf`, `virt-firmware`, `openssh`, `curl`, `rsync`, `binutils`,
  `sbsigntools`, `cryptsetup`, `dosfstools`, `mtools`, `util-linux`, `python`; read/write
  access to `/dev/kvm`; `swtpm` (step `identity`); `go` for a build (aSSH, `lib/assh.sh`)
- with `--no-build` / `--build`: the public keys the test build was signed with (every
  build exports them)
- `sudo` for `build.sh` (not with `--no-build`): asked once at the start, or for unattended
  runs (cron, CI) a rule without password:
  ```
  <user> ALL=(root) NOPASSWD: /path/to/safearch/build.sh
  ```
  ⚠️ That is root for whoever can write the checkout: `build.sh` runs the repository's
  scripts as root. Only on a build host where that is acceptable.
- TCP port 8790 free on `127.0.0.1`, 4 GiB RAM available (enough for one VM at a time),
  6 GiB + 4 GiB per combination free in `mkosi.test/`

Logs: `mkosi.test/vm/run-<time>/` (the build and release logs, the server check, each boot's
`test-vm.sh` output and serial log, what the checks saw). Not covered: real hardware, the
real distribution server (its setup and services), and the reboot when a release is replaced
while a machine boots.
