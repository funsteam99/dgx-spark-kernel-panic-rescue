# NVIDIA DGX Spark (GB10, ARM64) Kernel Panic Rescue Guide

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-NVIDIA%20DGX%20Spark%20%7C%20Grace%20ARM64-76B900.svg)](https://www.nvidia.com)

> Comprehensive root cause analysis, debugging pitfalls, and non-destructive rescue runbook for the known **`Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)`** issue on NVIDIA DGX Spark (Grace / GB10, ARM64) platforms after system or DGX Dashboard updates.

---

[繁體中文版救援指南 (Traditional Chinese Guide)](./RESCUE_GUIDE_ZH.md) | [English Rescue Guide](./RESCUE_GUIDE_EN.md)

---

## 📌 Problem Overview

After running system updates via DGX Dashboard Web UI or `apt upgrade`, the NVIDIA DGX Spark machine fails to boot and drops into a kernel panic:

```text
KERNEL PANIC!
Please reboot your computer.
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
```

The system automatically resets every ~30-60 seconds due to watchdog / kernel panic timeout, entering an infinite reboot loop. Standard keyboard shortcuts (`Shift`, `Esc`) fail to display the GRUB menu.

---

## 🔍 Root Cause Analysis

1. **Interrupted `dpkg` Trigger Chain**:
   During kernel updates (`linux-image-6.17.x-nvidia`), the DKMS module verification step (`nvidia-595.84`) encountered an existing module error (`Module already installed at version 595.84, override by specifying --force`), causing `dpkg` post-install script to exit with code 1.
2. **Missing `initrd.img`**:
   The update aborted **before** `update-initramfs` could build the initial ramdisk (`initrd.img-6.17.0-1029-nvidia`).
3. **Premature Reboot**:
   The machine was rebooted with the new kernel (`vmlinuz-6.17...`) set as the default GRUB target, but with **no matching initramfs image in `/boot`**, resulting in `unknown-block(0,0)` panic.

---

## ⚠️ Critical Troubleshooting Traps on DGX Spark

1. **Generic Ubuntu Server Live USB Issues**:
   Booting a generic `Ubuntu 24.04 Server ARM64` Live USB causes the USB controller to reset during kernel XHCI hand-off, cutting power to USB ports and freezing wired keyboards with `stdin: Invalid argument`.
2. **Hidden GRUB Menu**:
   `/etc/default/grub.d/no-grubmenu.cfg` overrides default GRUB behavior with `GRUB_TIMEOUT=0` and `GRUB_TIMEOUT_STYLE=hidden`, making it impossible to catch the GRUB menu interactively.

---

## 🚀 Golden Rescue Path (No Data Loss, 2-Minute Fix)

### Step 1: Boot into Previous Native Kernel via USB GRUB CLI

1. Insert any bootable USB drive to reach the GRUB menu.
2. Press **`c`** to open the GRUB command line (`grub>`).
3. Locate and boot the previous working native kernel on the NVMe disk:
   ```text
   grub> ls (hd0,gpt2)/boot/
   grub> set root=(hd0,gpt2)
   grub> linux /boot/vmlinuz-6.14.0-1015-nvidia root=/dev/nvme0n1p2 rw
   grub> initrd /boot/initrd.img-6.14.0-1015-nvidia
   grub> boot
   ```

### Step 2: Regenerate Missing `initramfs` and Un-hide GRUB Menu

Once inside the system:

```bash
# 1. Complete any interrupted package setups
sudo dpkg --configure -a

# 2. Rebuild initramfs for all kernels (including 6.17)
sudo update-initramfs -c -k all
sudo update-initramfs -u -k all

# 3. Un-hide GRUB menu & set 5-second timeout safeguard
printf "GRUB_TIMEOUT=5\nGRUB_TIMEOUT_STYLE=menu\nGRUB_RECORDFAIL_TIMEOUT=5\n" | sudo tee /etc/default/grub.d/no-grubmenu.cfg
sudo sed -i 's/^GRUB_TIMEOUT_STYLE=.*/GRUB_TIMEOUT_STYLE=menu/' /etc/default/grub
sudo sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=5/' /etc/default/grub

# 4. Update GRUB configuration
sudo update-grub
```

4. Reboot (`sudo reboot`). The system will now boot into the latest kernel (`6.17`) cleanly with all data intact.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
