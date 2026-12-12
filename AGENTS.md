\# AGENTS.md — Rinkai Kernel (POCO X7 Pro / rodin / MT6899)



\## Target \& Architecture

\- Device: POCO X7 Pro (`rodin`, MT6899 / Dimensity 8400-Ultra, 8x Cortex-A725).

\- Base: Android 15 Linux 6.6 GKI forked from `NEESCHAL-3/EVONIX-Kernel` (`hyperos/normal`).

\- Branch model: `main` MUST stay root-free (`noroot`). Root managers (KernelSU-Next, BakaSU, SukiSU) and SuSFS are injected strictly at CI build time, never committed to `main`.



\## Hard Safety Rules (Non-Negotiable)

1\. \*\*Branch \& PR only:\*\* Never commit or push directly to `main`. Create a feature branch (`pr1-\*`, `pr2-\*`, etc.) for every task.

2\. \*\*KMI / Struct ABI safety:\*\* Never add, remove, or reorder fields in core exported structs (`task\_struct`, `inode`, `mm\_struct`, `sk\_buff`, `file`, `super\_block`) without `ANDROID\_KABI\_RESERVE` / `ANDROID\_KABI\_USE`. Even with relaxed module CRC checks, struct layout shifts panic stock MediaTek `/vendor\_dlkm/\*.ko` modules.

3\. \*\*No silent config stripping:\*\* Never fix a build failure by disabling an existing `CONFIG\_\*` option without documenting the exact symbol dependency and confirming MTK vendor `.ko` compatibility.

4\. \*\*Windows NTFS checkout guardrails:\*\* This workspace uses Git sparse-checkout + `--assume-unchanged` on 13 case-colliding netfilter/litmus files.

&#x20;  - NEVER run `git add -A` or `git add .` blindly; stage only exact modified paths (`git add <path>`).

&#x20;  - NEVER run `git reset --hard` without notifying the user to re-apply `--assume-unchanged`.

&#x20;  - NEVER touch `drivers/gpu/drm/nouveau/`, `net/netfilter/xt\_\*`, or `include/uapi/linux/netfilter/xt\_\*`.

5\. \*\*Quota discipline:\*\* Do NOT run full-repo text searches across the entire Linux tree. Restrict inspection to targeted paths:

&#x20;  - `.github/workflows/`

&#x20;  - `Makefile`

&#x20;  - `arch/arm64/configs/`

&#x20;  - `drivers/power/supply/`

&#x20;  - `fs/` and `security/`

&#x20;  - `Documentation/evonix/` (for reference only)



\## Verification Standard

\- Every PR must report exact modified files, exact `defconfig` diff, and any KMI/struct impact.

\- State clearly whether a change is compile-verified in GitHub Actions or device-boot-verified on `rodin`.

