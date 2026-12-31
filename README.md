# Xiaomi Mi 10T / 10T Pro (apollo) kernel for LineageOS 24 — BakaSU + SUSFS + NoMount + Baseband-guard

Kernel 4.19.325 for `apollo` (SM8250), based on the official
[LineageOS/android_kernel_xiaomi_sm8250](https://github.com/LineageOS/android_kernel_xiaomi_sm8250)
branch `lineage-24.0` (base commit `6b34d2476`), with:

| Component | Version | Notes |
|-----------|---------|-------|
| [BakaSU](https://github.com/Baka-SU/BakaSU) | `v1.0.0-e2a78aaa`* | git submodule in `KernelSU/`, linked as `drivers/kernelsu`. 2026-12-31 update: no `Kconfig`/hook-check changes; `kernel/tools/static_export_check.mk` now always checks `inode_doinit_with_dentry` (previously only on kernels without `struct selinux_state`) — confirmed still `static` in our `security/selinux/hooks.c`, so the check passes — and adds a new check for `sel_sidtab_hash_stats_ops`, present in our `selinuxfs.c` since our sidtab uses the reverse-hash layout. Also: `alloc_anon_inode`/`alloc_file_pseudo` compat-detect flags for `file_wrapper.c` (only the former is active on our 4.19), a big `selinux_hide_auto.c` rewrite (self-contained in the submodule), and the standalone-module `kernel/Makefile` switched from matching `KMI=android17-6.18` to parsing `kernel.release` for `MO=` support (doesn't affect our in-tree build, which never used that path). *Upstream's git-tag-removal regression (since 2026-12-19) got worse: the hardcoded fallback in `KernelSU/kernel/Kbuild` itself changed from `v4.1.0` to `v1.0.0` — still purely cosmetic, actual commit is `e2a78aaa`, newer than the previous `07ca95c7`. 2026-12-19 update: new `policy/uid_policy.c` subsystem, SELinux resolves non-exported symbols via `kallsyms` now and requires `LOAD_POLICY` AVC permission for sepolicy patching, `ksud` execve hook can be disabled in late-load mode, dropped unused `KSU_TOOLKIT_SUPPORT` option, warning-cleanup let upstream drop several blanket `-Wno-*` suppressions. 2026-11-28 update fixes a regression where a failed SELinux policy-metadata snapshot made `selinux_hide` hard-abort instead of falling back to the backup lookup path. |
| [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) | v2.4.0 (patched 2026-12-13) | 4.19 patch + inline hooks from [JackA1ltman/NonGKI_Kernel_Build_2nd](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd). 2026-12-31 update is the biggest patch revision yet (~1000 changed lines in the mirror's patch file) and was ported with the same 3-way-merge technique, now across **22** hand-maintained files (zero conflicts): adds `scripts/kallsyms.c` and `scripts/link-vmlinux.sh` to the patch's scope for the first time — a new build-time `--ksu-susfs-symbol-hide` kallsyms-generation flag (wired through `CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS`, which we have enabled) that strips an exhaustive list of KernelSU/SUSFS symbol names from the kernel's symbol table entirely, rather than only filtering them at `/proc/kallsyms`-read time as the old `kernel/kallsyms.c` runtime hack did — applied cleanly on top as new files, the old runtime filter in `kernel/kallsyms.c` was left in place as a harmless extra layer since the new patch no longer touches that file at all. Also an important correctness fix: the `AS_FLAGS_*` bits (`SUS_PATH`, `SUS_MAP`, `OPEN_REDIRECT`, `SUS_PATH_SDCARDFS`, …) were being tested/set on `inode->i_state` — the wrong field, since those bits are meant to live in `inode->i_mapping->flags` (`struct address_space`) — now corrected everywhere, verified no stray `i_state`-based `AS_FLAGS_*` usage remains anywhere in the tree. Five of those 22 hunks (`fs/namespace.c`, `fs/super.c`, `fs/proc/task_mmu.c`, `fs/Makefile`, `mm/memory.c`) continue to be ported by hand for the `fs_context` mount-code reason noted below. No functional change to the SDCARD_FS sus-path fix beyond the i_state→i_mapping migration. |
| [NoMount](https://github.com/maxsteeel/nomount) | `v2.4.1` (`dev` @ `423ab60`) | copied into `fs/nomount/`, `CONFIG_NOMOUNT=y`. 2026-12-31 update (46 commits, bumped v2.4.0 → v2.4.1): large readdir/dentry-revalidation performance and correctness pass (bloom-filter child-lookup skip, per-file readdir cursor cookies instead of encoding position in high bits, fixed cached-backing-inode revalidation, backing ACL checks on virtual inodes, virtual inode size/alloc refresh during getattr, RCU-safe readdir pinning). `fs/nomount/Makefile` gained two more auto-detected compat flags for partially-backported `struct kstat` attribute fields (`NM_HAS_KSTAT_ATTRIBUTES`/`_MASK`) — both confirmed present in our `include/linux/stat.h`, so both are active. No `Kconfig` changes. 2026-12-19 update: upstream rebased/force-pushed `dev` and bumped to v2.4.0; added the `NM_HAS_ITERATE` field-signature compat flag. 2026-12-15 update was a large internal rewrite (~60 commits): inode/rule caching and revalidation overhaul, multipage key-payload batching, an `ANDROID_GKI_VFS_internal` namespace import for kernel 6.13+ (inactive on our 4.19). |
| [Baseband-guard](https://github.com/vc-teahouse/Baseband-guard) | `48d9fde` | git submodule in `security/baseband-guard`. `CONFIG_BBG=y`, `BLOCK_BOOT`/`BLOCK_RECOVERY` left off: protects the baseband/modem and other non-OTA partitions, while boot/recovery/dtbo stay flashable from a booted system. No upstream changes since 2026-11-28 (checked again 2026-12-31). |

The first commit of this branch is the untouched LineageOS `lineage-24.0` tree; the second commit
contains every change (`git show HEAD`). The SUSFS/NoMount configuration lives in
`arch/arm64/configs/vendor/xiaomi/apollo-bakasu.config`.

## Build

```sh
git clone --recurse-submodules <this repo>
cd android_kernel_xiaomi_sm8250_apollo
./build_apollo.sh
```

Needs clang + lld (the prebuilt release was made with Ubuntu clang 18.1.3), `flex`, `bison`,
`bc`, `git`. The result is `out/arch/arm64/boot/Image`.

## Install

Pack `Image` into an [AnyKernel3](https://github.com/liyafe1997/AnyKernel3) (`kona` branch) zip
as `kernels/Image` and flash it from recovery. It only replaces the kernel image; `dtb` and
`dtbo` stay as they are. **Keep a backup of your working `boot.img`.**

## Status

Boots and runs on the author's device with LineageOS 24 (Android 17). Not tested on other ROMs.
AOSP/LineageOS only — MIUI/HyperOS need a different display driver.

## Licenses

Kernel: GPL-2.0. BakaSU: GPL-2.0 (kernel part) / GPL-3.0. NoMount: GPL-3.0.
