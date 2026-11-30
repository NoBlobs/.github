<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

# NoBlobs — Clean-room Free Firmware Implementations

Independent **clean-room free software firmware** for the closed on-SoC subsystems of RISC-V SoCs — starting with the **SpacemiT K1** and **SpacemiT K3** (DDR training, GPU, and VPU).

Full documentation portal: <https://noblobs.github.io>

---

## Firmware Repositories

### [SpacemiT K1](https://noblobs.github.io/spacemit-k1/)

| Hardware IP | Target Host ABI / Driver | Repository |
|---|---|---|
| **SpacemiT K1 DDR** (LPDDR4 / LPDDR4X) | Mainline U-Boot SPL (`ddr_fw.bin` slot or native SPL driver) | [`SpacemiT_K1_DDR`](https://github.com/NoBlobs/SpacemiT_K1_DDR) (standalone), [`u-boot` `k1-native-ddr`](https://github.com/NoBlobs/u-boot/tree/k1-native-ddr) (integrated) |
| **Imagination Rogue BXE-2-32** (`36.29.52.182`) | Mainline Linux `Imagination` DRM + Mesa `pvr` | [`Imagination_Rogue`](https://github.com/NoBlobs/Imagination_Rogue) |
| **Arm China Linlon V5 VPU** (`0x56635002`, 2 cores) | Vendor Linux `mvx` driver | [`ARM_Linlon-V5`](https://github.com/NoBlobs/ARM_Linlon-V5) |

### [SpacemiT K3](https://noblobs.github.io/spacemit-k3/)

| Hardware IP | Target Host ABI / Driver | Repository |
|---|---|---|
| **SpacemiT K3 DDR** (LPDDR5 PMU ARC) | U-Boot SPL (PHY PMU load / message block) | [`SpacemiT_K3_DDR`](https://github.com/NoBlobs/SpacemiT_K3_DDR) |
| **Imagination Rogue BXM-4-64** (`36.56.104.183`) | Mainline Linux `Imagination` DRM + Mesa `pvr` | [`Imagination_Rogue`](https://github.com/NoBlobs/Imagination_Rogue) |
| **Arm China Linlon V5 VPU** (`0x56635002`, 4 cores) | Vendor Linux `mvx` driver | [`ARM_Linlon-V5`](https://github.com/NoBlobs/ARM_Linlon-V5) |

---

## Firmware Test Harnesses

| Repository | Role |
|---|---|
| [`testGpuFwVulkan`](https://github.com/NoBlobs/testGpuFwVulkan) | Headless Vulkan workloads through Mesa `pvr`; every result checked on the CPU |
| [`testGpuFwLinuxPvr`](https://github.com/NoBlobs/testGpuFwLinuxPvr) | Direct DRM UAPI tests against mainline `Imagination` (no Mesa); lifecycle, fault, and ioctl replay coverage |

---

## Clean-Room Architecture

This organization is the **independent implementation team** (stage 3) in a three-stage clean-room workflow:

1. **Hardware Analysis** ([`NoBlobs-dirtyTeam`](https://github.com/NoBlobs-dirtyTeam), private repositories) — Investigates hardware and firmware behavior in isolation.
2. **Public Specification & Audit** ([`NoBlobs-docsClean`](https://github.com/NoBlobs-docsClean)) — Filters and publishes fact-only hardware contracts ([portal](https://noblobs-docsclean.github.io)), with **no proprietary code, disassembly, decompiled symbols, internal strings, or binary blobs**.
3. **Independent Implementation** ([`NoBlobs`](https://github.com/NoBlobs), this organization) — Consumes only those public specifications and open-source standards to build independent free software firmware from scratch.

See the [Clean-Room Process & Firewall](https://noblobs.github.io/clean-room/) for details.

---

## Licensing

Portal documentation is licensed under **Creative Commons Attribution-ShareAlike 4.0 International (`CC-BY-SA-4.0`)**. Individual firmware repositories retain their own free software licenses (for example GPL-2.0 or GPL-3.0-or-later) as stated in each repository.
