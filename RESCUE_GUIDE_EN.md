# NVIDIA DGX Spark (GB10, ARM64) Kernel Panic Rescue & Postmortem

## 📌 1. Symptoms & Background

* **Hardware**: NVIDIA DGX Spark (GB10 / Grace Blackwell Architecture, ARM64 / AArch64)
* **Trigger**: System update via DGX Dashboard Web UI or `apt upgrade`.
* **Error Message**:
  ```text
  KERNEL PANIC!
  Please reboot your computer.
  Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
  ```
* **Observed Behaviors**:
  - The machine drops into kernel panic, halts for ~30-60s, then reboots via hardware watchdog, looping continuously.
  - Standard keys (`Shift`, `Esc`) fail to bring up the GRUB menu (either trapped by AMI Aptio UEFI Setup or boots directly).

---

## 🔍 2. Deep Root Cause Analysis (Known Community Issue)

This is a well-documented issue on the NVIDIA Developer Forums.

### The Trigger Sequence:
1. **DKMS Module Installation**: During the installation of `linux-image-6.17.0-1029-nvidia`, the DKMS trigger attempted to build/install NVIDIA 595.84 drivers.
2. **Postinst Exit Code 1**: DKMS flagged an existing driver error (`Module already installed at version 595.84, override by specifying --force`), terminating the postinst script with exit code 1.
3. **Aborted `update-initramfs`**: Because `dpkg` aborted, `update-initramfs` was never executed for kernel `6.17.0-1029-nvidia`.
4. **Premature Reboot**: A reboot occurred before the missing initial ramdisk could be created.
5. **Panic**: The bootloader loaded `vmlinuz-6.17...` pointing to non-existent `initrd.img-6.17.0-1029-nvidia`, leaving the kernel unable to load NVMe drivers to mount `/` (`unknown-block(0,0)`).

All data on the NVMe disk is 100% intact and undamaged.

---

## ⚠️ 3. Troubleshooting Pitfalls & Hardware Specifics

### Trap 1: Generic Ubuntu Server Live USB Keyboard Freeze
* **Symptom**: Booting a generic Ubuntu 24.04 Server ARM64 ISO leads to keyboard backlight turning off and freezing, throwing `stdin: Invalid argument` and `Unable to find a medium containing a live file system`.
* **Reason**: Generic Ubuntu Server kernels lack DGX Spark's proprietary board XHCI PHY power management hand-off drivers, cutting power to USB ports when the Linux kernel initializes.

### Trap 2: Hidden GRUB Menu with Zero Timeout
* **Symptom**: Holding Shift or pressing Esc never displays the GRUB menu.
* **Reason**: `/etc/default/grub.d/no-grubmenu.cfg` overrides default GRUB settings with:
  ```text
  GRUB_TIMEOUT=0
  GRUB_TIMEOUT_STYLE=hidden
  GRUB_RECORDFAIL_TIMEOUT=0
  ```

---

## 🚀 4. Golden Rescue Path (SOP)

### Stage 1: Boot into Previous Native Kernel via USB GRUB CLI

1. Plug in any bootable USB drive to display the GRUB boot menu.
2. Press **`c`** to enter the GRUB command line (`grub>`). (Keyboard functions normally under UEFI).
3. Identify and boot into the previous working native kernel on the NVMe drive:
   ```text
   grub> ls (hd0,gpt2)/boot/
   # Locate a version with both vmlinuz and initrd.img (e.g., 6.14.0-1015-nvidia)

   grub> set root=(hd0,gpt2)
   grub> linux /boot/vmlinuz-6.14.0-1015-nvidia root=/dev/nvme0n1p2 rw
   grub> initrd /boot/initrd.img-6.14.0-1015-nvidia
   grub> boot
   ```
4. The system boots natively using the working 6.14 kernel with full keyboard, screen, and network connectivity restored.

---

### Stage 2: Permanent In-System Repair

Execute the following commands in the terminal (locally or via SSH):

```bash
# 1. Complete interrupted package configurations
sudo dpkg --configure -a

# 2. Generate missing initramfs for all kernels (including 6.17-1029)
sudo update-initramfs -c -k 6.17.0-1029-nvidia
sudo update-initramfs -u -k all

# 3. Un-hide GRUB menu & set 5-second timeout
printf "GRUB_TIMEOUT=5\nGRUB_TIMEOUT_STYLE=menu\nGRUB_RECORDFAIL_TIMEOUT=5\n" | sudo tee /etc/default/grub.d/no-grubmenu.cfg
sudo sed -i 's/^GRUB_TIMEOUT_STYLE=.*/GRUB_TIMEOUT_STYLE=menu/' /etc/default/grub
sudo sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=5/' /etc/default/grub

# 4. Update GRUB configuration
sudo update-grub
```

---

## 🛡️ 5. Future Maintenance & Prevention

1. **Verify `/boot` before rebooting after updates**:
   ```bash
   ls -la /boot/initrd.img-*
   ```
   Ensure the newly installed kernel version has an accompanying `initrd.img` (~75-85 MB).
2. **Maintain the 5-Second GRUB Timeout**:
   Keeping a 5-second menu ensures that if any future kernel update fails, you can select `Advanced options for Ubuntu` at boot to easily roll back without external rescue media.
