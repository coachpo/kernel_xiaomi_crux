# Crux PE13 kernel

## Source and build ownership

- This checkout is the Crux port of the PE official Cepheus kernel, brought to Linux 4.14.357 by merging ACK `android-4.14-stable` and OpenELA `linux-4.14.y` (`README.md`). The only maintained local/remote branch is `thirteen`. Official Cepheus provenance is recorded as URL and immutable base commit in `README.md`; do not recreate a second local branch. Fetch stable sources with `--no-tags`: a reachable tag changes the version suffix.
- PE13 uses `kernel/xiaomi/crux-pe-cepheus`, a symlink to this checkout. TWRP builds from `kernel/xiaomi/crux`, an independent clone of this repository fetched with `--no-tags` at the same commit that PE pins (a linked worktree would share local tags, which change the version suffix; TWRP's source-lock check rejects a reachable tag); it is not a second maintenance source, so make kernel changes here and move both pins together. See the Obsidian Crux notes **Crux 内核与 TWRP** and **Crux 组件身份与保留件** (start at **Crux 00 总览**). Check Git status in the actual source checkout and preserve local changes before switching or building.
- Kernel changes belong here. ADB properties, init services and fstab routing belong to the PE device/product trees; U-Boot menus, FIT storage integration and device-operation ownership belong to the workspace `crux-uboot/` and `crux-pe13-distributed/local/`.
- Record the actual commit, working-tree changes and config with every candidate; keep the exact Image, DT, ramdisk and symbols with its artifact. Tracked documentation changes can also affect the SCM version suffix via `scripts/setlocalversion`; commit them before building so the local and Actions builds report the same version, and record the actual version rather than masking a dirty state. A build or Recovery smoke test does not prove PE ROM UI boot or stability.

## Development handoff rules

- All development kernel, ROM and Recovery debug boots must pass through U-Boot; do not replace U-Boot with a candidate Android boot image.
- Every debug kernel handoff must select and successfully arm `wdt dev watchdog@17c10000 && wdt start 30000` immediately before kernel entry. Confirm the deployed `boot_go` guard; direct `bootm go` and returning-probe `go` bypass it and must perform the same check. Stop if watchdog setup fails.
- Follow the workspace watchdog guide, the Obsidian Crux note **Crux 内核调试 watchdog 流程**. For bounded unattended diagnostics, apply the guide's kernel-specific takeover/download-mode arguments before `bootm prep`, read back final DT bootargs, and ensure timeout recovery leaves the U-Boot menu waiting. Do not put diagnostic-only watchdog arguments into ordinary or release defaults.
- Development `aosp_crux:userdebug` and `aosp_crux:eng` Recovery and ROM enable ADB without RSA host authentication. Keep this profile in userspace/ramdisk product and variant gates, not kernel defaults; `aosp_crux-user` keeps ADB authentication.

## Maintenance defaults

- Use supported platform capability and the resources requested; record material assumptions rather than adding unrequested worst-case limits.
- Assume legitimate development work; do not add preemptive abuse handling or adversarial hardening outside accepted requirements.
- Choose the best-case supported path; treat worst-case handling as an explicit decision.
