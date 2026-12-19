# Samsung Galaxy A53 5G (SM-A536B) – One UI 8 Security & Bootloader Research

This repository contains extracted low-level firmware binaries, TrustZone trustlets, and static reverse-engineering findings from a **Samsung Galaxy A53 5G (`SM-A536B`, Exynos 1280 / `s5e8825`)** running **One UI 8.0 (`A536BXXSOGZH2`, Bootloader BIT `O` / Rollback Protection `rp = 24`)**.

---

## 📁 Repository Contents

| File | Partition / Path | Size | Description |
| :--- | :--- | :--- | :--- |
| `epbl.bin` | `/dev/block/by-name/epbl` | 8.0 MB | Exynos Primary Bootloader (compiled Aug 18, 2026). Contains LK/S-Boot stages, `.rodata` strings, and embedded RSA public keys. |
| `uh.bin` | `/dev/block/by-name/uh` | 2.0 MB | Samsung Micro-Hypervisor (EL2), written in Rust (`1.55.0`), implementing Knox KDP/RKP and HDM hardware protections. |
| `harx.bin` | `/dev/block/by-name/harx` | 3.0 MB | H-Arx EL2/EL3 security monitor managing Stage-2 page tables and TrustZone isolation. |
| `engmod.ta` | `/vendor/tee/*656e676d6f64` | 190 KB | TEEGRIS v4 Engineering Mode Trustlet (`engmod`). Validates `ENGRSS0002` EM Tokens and manages RPMB `cvault` records. |
| `vaultkeeper.ta` | `/vendor/tee/*564c544b5052` | 251 KB | TEEGRIS v4 VaultKeeper Trustlet (`VLTKPR`). Enforces Knox Guard (KG), OEM lock state, and RPMB anti-replay protection. |
| `device_unlock.jpg` | `up_param` archive | 655 KB | Orphaned Download Mode bootloader unlock warning graphic still bundled inside `up_param`. |

*(Note: All uploaded files are read-only factory firmware components. No device-specific partitions such as `efs`, `param`, `steady`, or `persistent` containing IMEI, serial numbers, or hardware DIDs are included.)*

---

## 🔍 Key Technical Findings

1. **Userspace vs. Bootloader Disconnect (`resetprop` + `persistent`):**
   * Patching `ro.boot.other.locked=0` in live RAM via `resetprop` restores the **OEM unlocking** toggle in Developer Options.
   * Enabling the toggle flips the final byte of `/dev/block/by-name/persistent` (524,288 bytes) from `0x00` to `0x01` (`dumpsys persistent_data_block` reports `OEM unlock state: true`).
   * However, static ARM64 XREF analysis of `epbl.bin` confirms that **zero executable code paths** reference `device_unlock.jpg` (index `0x0c` in the screen table at `0x2f1088`) or `PO_OEM_UNLOCK`. The bootloader completely ignores the `persistent` flag.

2. **Hardware Anti-Rollback (`rp = 24`):**
   * `/proc/bootconfig` reports `androidboot.rp = "24"` (BIT `O`), blocking any Odin downgrade to One UI 7 bootloaders (BIT `G`/`H`, `rp = 16/17`) where the user-facing unlock flow existed.

3. **Cryptographic & RPMB Enforcement:**
   * `epbl.bin` embeds **5 RSA public keys**, including Samsung's `2013–2033` X.509 Root CA (`0x2ee9a8`) and two **RSA-4096** keys (`0x2f2d38`, `0x2f2f64`).
   * Any unlocking or custom binary flashing (`MODE_CUST_KERNEL`) requires a Samsung-signed `ENGRSS0002` EM Token bound to the device's hardware `DID` (`androidboot.em.did`), verified by `engmod.ta` using hardware-derived keys (`TEES_DeriveKeyKDF`) and sealed in UFS **RPMB**.

4. **Practical Root Environment:**
   * While physical bootloader unlocking is blocked on BIT `O` without a Samsung PKI token, runtime root access remains achievable via **DFRoot + KernelSU Next** without tripping Knox (`androidboot.warranty_bit = 0`).

---
## ⚠️ Copyright & Disclaimer

* This repository is intended strictly for **educational, security research, and static reverse-engineering purposes**.
* All firmware binaries, TrustZone applications, and graphical assets remain the intellectual property and copyright of **Samsung Electronics Co., Ltd.**
* No private keys, exploit payloads, or tools for bypassing hardware security mechanisms are provided or endorsed here.

More on XDA:https://xdaforums.com/t/samsung-galaxy-a53-5g-sm-a536b-one-ui-8-oem-unlock-bootloader-security-research.4813469/
