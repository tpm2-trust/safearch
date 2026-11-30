# PLAN

Finished plans are in the git history (`git log -p PLAN.md`): package source
(repos.conf), netboot docs consistency, netstick, network UKI below 80 MiB,
T450s findings with usb/network aligned, the identity made once with unattended
updates (83b7cc2), one `safespace` command, moving and clearing the identity, SHA-1
on the T450s, the identity through aSSH, the PIN-moved host key, the TPM2 binding,
the os-release name, firmware by package, the cleanup (one place for everything, 2731e8d), the machine-id before the network and one
configuration on the build host (2f20ca7).

## Still open from earlier plans

- **build.sh has no lock:** a second build started while one runs deletes the first one's
  `.parts-*` directory at its start (seen 2026-10-21: the first build failed). Proposal: `flock`
  on the output root.

- usb variant: boot the current build in QEMU (explicit `KernelInitrdModules=` list).
- `fluidsynth.service` (user unit from vlc-plugin-fluidsynth) fails without a
  SoundFont: mask it in the image? (proposal, not decided)
- netstick: QEMU boot of a netstick image not tested.

---

# PLAN: the Strix workflow (`fix/strix-workflow`)

Status: **workflow added**; waiting for the owner's `STRIX_LLM`/`LLM_API_KEY`, the merge into
`dev` (a manual run needs the file on the default branch) and a run.

## Goal

The Strix AI penetration test as in assh and kira, the same file (Strix's official GitHub
Actions setup, made explicit).

## Steps

- [x] 1. `.github/workflows/strix-security-scan.yml`: aSSH's file with `submodules: true`
      (the `assh/` pin, as kira's): manual runs (standard by default) always; PRs only from a
      branch ending in `pentest`, scoped to their diff against the base; manual runs the whole
      tree; exit 0/1/2 decide the job; the console uploaded; provider refusals counted.
- [ ] 2. The owner sets the secrets `STRIX_LLM` and `LLM_API_KEY`.
- [ ] 3. PR into `dev`, merged with a merge commit; a manual run.

---

# PLAN: a stale preselection boots the first combination

Status: **done**, `tests/run.sh` 348 passed, 0 failed; `tests/vm.sh` after acknowledgement.

## Goal

A `SafespaceSelect` or `SafespaceSelectOnce` naming a combination this build does not have
no longer stops the boot: the first combination boots, and the wrong preselection stays
visible. Replaces the stop documented in `select`, README and SECURITY.md.

## Steps

- [x] 1. `select`: an unknown name from a variable boots the first combination (measured under
      its own name), recorded in `/run/safespace/combination-fallback`.
- [x] 2. `identity`: no new identity on such a boot; an existing one of the first combination
      is released as usual.
- [x] 3. `safespace`, `state.sh`, the login: say so.
- [x] 4. `tests/run.sh`; a stale-variable boot in `tests/vm.sh`.
- [x] 5. README, SECURITY.md.

Still stopping the boot: an unknown `safespace.select=`, a chain with a malformed entry or a
layer without a hash, no `safespace.root.*`, a dm-verity refusal. Failures after the choice
(a download, too little RAM) are out of scope: PCR 15 is already extended by then.

## What breaks

Nothing to redo on a machine. A stale preselection no longer stops the boot.

---

# PLAN: PCR 15 hardening and the one PCR rule (feat/close-pcr15)

Status: **done**, `tests/run.sh` passes; `tests/vm.sh` after acknowledgement. The
workspace's PLAN.md holds the confirmed plan (E1, E6, F1).

## Goal

The extend that closes PCR 15 in the initrd stops the boot when it fails; what runs while the
CA is open is said; the slots follow the one rule.

## Steps

- [x] E1. `identity`: a failed `sealed` extend with a TPM present ends the unit with an error,
      `FailureAction=reboot-force` (the owner's decision: no emergency shell with PCR 15 at the
      combination alone); tests with the mock extend.
- [x] E2. `identity`: a failed `sealed` extend runs `assh close` (aSSH's ladder) first; the
      reboot only if all of it fails. `tests/run.sh` covers both with stubs; `tests/vm.sh` forces
      no failed extend, so neither way has run on a VM.
- [x] E6. SECURITY.md: the CA open from `sealed` until the agent's close, accepted; the
      initrd-certified host key an option.
- [x] F1. `IDENTITY_SLOTS="0,2,4,7+11 7+11"`; tests; `tests/vm.sh`'s expectations (an update
      certifies through slot 1); SECURITY.md (PCR 4).

---

# PLAN: aSSH's CA closes by PCR 15 in its own policy (feat/close-pcr15)

Status: **done (2026-11-01)**, `tests/run.sh` 331 passed, 0 failed; `tests/vm.sh` after
acknowledgement. Replaces the plan "aSSH at 93d79df" (the window index W), which aSSH
dropped (the workspace's PLAN.md: three closes tried, PCR 15 chosen).

## Goal

The CA's own policy holds PCR 15 at its open value - the combination as the root sees it -
and the agent's extend ("assh-close") closes it. No window index, no `ASSH_CA_WINDOW`.

## Steps

- [x] 1. `assh/` at aSSH 6fd55d5 (the close in the CA's policy, the TPM open wait).
- [x] 2. `safespace.conf`: `IDENTITY_SLOTS="0,2,7+11 7"` - no slot reads PCR 15.
- [x] 3. `lib/settings.sh`: a slot with PCR 15 is refused (the CA's own), the machine-id's
       seal still needs it; `lib/assh.conf.in` without `ASSH_CA_WINDOW`.
- [x] 4. `identity`: `ca create --open-events "safespace-combination:<name>,safespace-identity:sealed"`
       (the CA open in the creating boot, per combination) instead of `--events 15:...`.
- [x] 5. `assh-agent.service`: `ConditionSecurity=tpm2` instead of the device node (the
       agent waits for a node that comes late, and closes once it is there),
       `ExecStopPost=assh close`.
- [x] 6. SECURITY.md, README, `tests/run.sh`, `tests/vm.sh` (slot IDs, the restart message,
       `tests/vm.policy.conf`).
- [ ] 7. `tests/vm.sh` (after acknowledgement).

## What breaks

An identity made before is not certified any more: its CA's policy has no PCR 15 and its
slots read it - `safespace identity clear`, and the next boot makes it again (new
`@cert-authority` line for the clients). Images are rebuilt.

---

# PLAN: each layer built once - the roots as verified layers, stacked by the initrd

Status: **confirmed 2026-10-27** (the user: "write it. clean up old caches / produced builds
and then start implementing"). The full tests/vm.sh once the user acknowledged the rework as
complete (AGENTS.md).

**Done 2026-10-27**: tests/vm.sh run-20261027-191547, all 48 passed (every boot stacked its
combination's layers - base alone as erofs, base+docker as read-only overlayfs - every layer
verified, the identity certified, the update and the policy build); tests/run.sh 335 passed.
Found by the first boots: without root= nothing creates /sysroot in the initrd (stack does);
usb-bootdev's messages now reach the console too. A real build
(combined_20261027-1754) went through every check and the proof, and release.sh's checks
pass on it. Measured (step 1): base tree 83 s, base image 99 s, docker tree 28 s + layer 26 s,
debug tree 29 s + layer 15 s - the whole build 4 min 50 s (before: 6-12 min); the build
584 MiB instead of 1.4 GiB, the layers 392 + 97 + 5 MiB instead of roots of 392 + 489 + 397
MiB. Found by the checks on the way: the base's tree must be built with the image's boot
steps (kernel-install's entry-token, the signed systemd-boot), or every layer lacks them.

Today every combination is a root of its own: base 392 MiB is in root (392), containers
(489) and debug (397) - 1278 MiB per release for about 500 MiB of different content, and
every combination runs the whole mkosi pipeline. A group becomes a **layer**: built once,
shipped once, stacked at boot.

The experiment (2026-10-27, unprivileged, not in the repository) showed:
- mkosi's own `Overlay=` cannot make our layers: it drops every path the base has
  (/etc/group, /etc/gshadow, ld.so.cache, fstab, the combination file) - made for sysexts,
  which may only add.
- What works: the combination built in full on a copy of the base (`BaseTrees=`, 31 s instead
  of 51 s), the layer = every path that is new or differs (type, mode, owner, content,
  xattrs: 168 paths for docker), and base + layer stacked read-only equal to the full tree:
  24847 entries each, **0 differences**. No base package changed, nothing deleted.
- erofs (zstd 6): base 389 MiB, docker layer 96 MiB, the full root 486 MiB; the layer
  verifies against its own root hash.

## Rules

- **A layer is a group, on exactly one parent**: a combination is a chain - base first,
  then its groups in the order COMBINATIONS names them; a group that lies on different
  parents in two combinations is refused (one layer per group, built once). Layers only
  stack, never combine freely.
- **A layer only adds**: the build stops when a layer changes a base package (manifests),
  deletes a path of the layer below, or touches the kernel (/usr/lib/modules, /boot, /efi).
- **Proved at every build**: the layers stacked as the initrd stacks them equal the
  combination built in full, file for file (type, mode, owner, content, xattrs).
- **dm-verity as today, per layer**: each layer an erofs image with its hash tree; its root
  hash on the signed command line. Opened by the initrd with `--panic-on-corruption`, stacked
  read-only: overlayfs without an upper layer, `ro,metacopy=off,redirect_dir=off,index=off`
  (one layer: the erofs device itself). Nothing writable, nothing from outside the signed
  images.
- **The identity does not change**: PCR 15 measures the combination's name before anything is
  opened; the signed command line fixes which layers that name means.

## Steps

1. **Measure** where a build's time goes (build.sh logs every step's duration), before and
   after.
2. **Build** (build.sh, lib/layers.sh): the base as a tree (`Format=directory`, the package
   database kept), then the base image (`BaseTrees=` that tree, `Format=disk`: UKI, initrd,
   systemd-boot, the base's erofs and verity as today); every further layer as a tree on its
   parent's tree (`BaseTrees=`, its group's profile); /var moved into /usr/share/factory after
   (one function for mkosi.finalize and build.sh); the layer = the difference to the tree
   below (the base: extracted from its image, exactly what the machine gets); the checks and
   the proof above; erofs (zstd 6) and dm-verity per layer. mkosi.postinst runs again on a
   copy (the users exist: only the group memberships; the docker fstab line once).
3. **Compose** (lib/compose.sh): the command line `safespace.layer.<layer>=<hash>` per layer and
   `safespace.root.<combination>=<layer>,<layer>...` (bottom first); no root=/rootfstype=
   (mkosi.conf), `systemd.gpt_auto=0` (+ rd.); the files root-<layer>.img/.verity,
   roothash-<layer>, manifest-<combination>.json; the stick layout one pair per layer;
   compose_check per layer.
4. **Initrd**: select reads the chain and the layers' hashes (an unknown layer stops the boot);
   usb-bootdev and netroot open every layer of the chosen combination (netroot downloads only
   those) and mount the stack at /sysroot themselves, before systemd-volatile-root and
   initrd-root-fs.target.
5. **Release, server, stick**: release.sh, lib/verify.sh (every layer against its signed
   hash; COMBINATIONS and LAYERS in the release file), server/safespace-netboot, burn.sh,
   diagnose.sh, lib/stick.sh, test-vm.sh, hwtest-image.sh.
6. **Tests and docs**: tests/run.sh (fixtures as layered builds; chains, refused chains, the
   diff, the proof, deletions refused, the initrd's stacking), tests/vm.sh (root=overlay for a
   layered combination, erofs for base alone; sizes); README, SECURITY.md, NETBOOT.md,
   AGENTS.md.
