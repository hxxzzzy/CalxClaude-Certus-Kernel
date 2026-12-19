# 🐧 Swiftz Kernel - certus (Linux 4.9.337)

**Swiftz** is a kernel brand. This release is `Swiftz-certus` for the Redmi 6 (cereus / cactus).

Linux **4.9.337** (latest 4.9 stable) for the Redmi 6 family (MT6762/MT6765, PowerVR GE8320),
built to run on the **existing ALPS vendor partition** (the same vendor used by the
4.9.190-4.9.200 kernels), so WiFi, Bluetooth, GPS, FM, audio and modem keep working.

> 🔒 **This release has no overclock and no overvolt.** Stock CPU/GPU frequencies and voltages are kept.
> ⚡ **Overclock: coming soon**, as a separate build.

## 🧬 Base & upstream
| | |
|---|---|
| **Upstream** | kernel.org `linux-4.9.y` stable, **4.9.337** |
| **Base tree** | Xiaomi MT6765 open-source kernel (cereus), ALPS/MediaTek vendor drivers |
| **Kernel branch** | **4.9 LTS** |
| **Support status** | ⛔ **EOL**: 4.9.337 is the final release of the 4.9 series (upstream ended support in January 2023), so it gets no more upstream security fixes |
| **Toolchain** | Proton Clang 13 |
| **Defconfig** | `certus_defconfig` |

> ℹ️ 4.9 is the newest kernel the ALPS vendor blobs of this phone can run, so it is as far as this device can go without replacing the vendor.

## 🎛️ Variants
| Variant | For | Notes |
|---|---|---|
| `quiet` | daily use | minimal logging, panic-on-oops off |
| `debug` | bug reports | bigger log buffer, panic-on-oops on, crash log saved to pstore |

## 📝 Changelog
**🧱 Base**
- Updated from 4.9.200 to **4.9.337** (upstream stable fixes)
- Built with Proton Clang 13 through GitHub Actions

**🔌 Compatibility with the old ALPS vendor (the hard part)**
- Vendor `.ko` modules built for 4.9.190 now load (force-load + version-check bypass)
- Kernel data layout kept compatible with those modules (TIMER_STATS and MEMCG off)
- `CONFIG_DYNAMIC_DEBUG` kept on: the vendor modules need `__dynamic_pr_debug`
- ION: fixed warning flood from the newer `user_ref_count` hardening
- ram_console: fixed a `BUG()` crash on old ALPS bootloaders (LK)

**🛡️ Stability**
- Fixed a kernel panic when audio starts (opening some apps / raising volume):
  upstream's new buffer clear in `snd_pcm_hw_params` used `DC ZVA` on device-mapped
  audio memory and caused an alignment fault. Now uses `memset_io`
  (the buffer is still cleared)
- PSI enabled so Android's lmkd works (without it nothing gets killed under memory pressure)
- pstore window fixed: crash logs now survive reboot (`/sys/fs/pstore/console-ramoops`)

**✨ Features**
- KernelSU (ReSukiSU / BakaSU, manual hooks)
- zram with zstd, EROFS, exFAT, NTFS, USERFAULTFD
- BBR + fq TCP congestion control
- I/O scheduler default: deadline
- GPU DVFS responsiveness tweak (GED margin lowered a bit)
- `quiet`: RT-throttle printk spam silenced

## 📱 Requirements
- Redmi 6 / 6A with an **ALPS (MediaTek) vendor**, Android 10-based vendor
- Tested with Evolution X (Cipher OS base port). Other ROMs untested
- Unlocked bootloader, TWRP

## 🚀 Install
1. Download the Kernel on Release Page (`quiet` or `debug`)
2. Flash the Kernel zip in TWRP
3. Wipe cache/dalvik, reboot

## ⚠️ Known issues / not included
- Double-tap-to-wake is not included (needs driver work)
- Fingerprint, barometer and USB-PD log errors are normal, the Redmi 6 has no such hardware
- SELinux: some `vold` denials show in enforcing mode, no visible impact so far
- Only tested on one device; please report problems with `debug` + the pstore log

## 🙏 Credits
- **Cal (hxxzzzy)** - testing and every boot log that made the fixes possible
- **Claude (Anthropic)** - log analysis, build patches, scripts
- **Gemini** - early help getting the tree to compile
- **ReSukiSU / BakaSU** - KernelSU integration
- **kdrag0n** - Proton Clang
- Linux kernel stable team and MediaTek/Xiaomi for the OSS source
