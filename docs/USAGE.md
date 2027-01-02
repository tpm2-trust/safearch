# Everyday use

The common tasks on the build host, a distribution server and a machine, in one table.

## Everyday use

| Task | Command |
|---|---|
| Build | `sudo ./build.sh` (every combination of `COMBINATIONS`; `-f` to rebuild unchanged; erofs threads: all CPUs, `EROFS_WORKERS=`, `--workers N` for this run) |
| Change what is built or how | `safespace.local.conf` (the keys: `safespace.conf`), then `sudo ./build.sh` |
| Release | `./release.sh [--build BUILD] [--push safespace@<server>]` (an older `--build` = going back) |
| Builds on this host | `./build.sh list`, `./build.sh show BUILD`, `./build.sh diff A B`, `./build.sh prune` |
| On a distribution server | `safespace-netboot status`, `sudo safespace-netboot verify`, `journalctl -u safespace-netboot-verify` |
| Other mirror / newest packages | `SNAPSHOT=`/`MIRROR=` in `safespace.local.conf` (["Package source"](CONFIGURATION.md#package-source-snapshot-and-mirror)) |
| Update packages | `./update-snapshot.sh && sudo ./build.sh -f` |
| Update shipped images | edit `docker-images.txt`, `./fetch-images.sh`, `sudo ./build.sh -f` |
| Force reinstalling all packages | `sudo ./build.sh -ff` |
| Show the resolved configuration | `mkosi --profile=<group>… summary` (a combination's groups) |
| Look inside the image | `sudo mkosi shell` (with `--profile=<group>` per group) |
| Test in a VM (no root) | `./test-vm.sh` / `./test-vm.sh --secure-boot`, or `./test-vm.sh --netboot` (DHCP + HTTP boot, no disk; needs `qemu-desktop edk2-ovmf`, for Secure Boot `virt-firmware`) |
| Machine does not boot the stick | `./hwtest-image.sh`, write `mkosi.test/hwtest.img` with `dd`, try the menu entries in order |
| Burn / check (usb) | `sudo ./burn.sh [IMAGE\|URL] /dev/sdX`, `sudo ./diagnose.sh [--db-cert db.pem] /dev/sdX` |
| Diagnostic tools on a machine | `sudo safespace select debug --once`, reboot (the combination `debug`) |
| Run the tests | `tests/run.sh` (no root; `tests/run.sh keys server` for single parts); `tests/vm.sh` (build, release, boots in QEMU) |
| Delete old builds / the caches | `./build.sh prune` / `sudo ./build.sh purge-cache [--packages]` |

**CPUs, disk, RAM:** most of the build time goes into compressing the erofs root.
`build.sh` gives `mkfs.erofs` all available CPUs (`nproc`, which respects CPU affinity and
limits), unless `--workers N` (this run) or `EROFS_WORKERS=N` in `safespace.local.conf`
(this host) says otherwise, e.g. to leave cores free on a shared host
(`--workers=0` would mean single-threaded, not "all"). zstd for the initrd already uses all
cores. Before a build it checks the free disk space where the build lands (8 GiB + 3 GiB per
combination: each disk image next to the parts of the combinations before it) and in `/var/tmp` (mkosi's work tree, ~8 GiB), and stops if there is
too little; with less than 2 GiB RAM available it warns. The log shows what it found
(`resources: … CPUs, … GiB RAM …`). The host needs the same tools as listed under ["Deploy
from scratch"](DEPLOY.md), plus the Secure Boot keys (see [Secure Boot keys](SECURE-BOOT.md#secure-boot-keys)).

Caches: `mkosi.pkgcache/` (packages) and `mkosi.cache/` (installed system,
`Incremental=yes`). The cache skips package installation, not the erofs compression, which
runs on every build. After editing `Packages=`, build with `-ff` to be safe.
