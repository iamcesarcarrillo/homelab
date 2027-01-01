# Ubuntu `(initramfs)` Boot Failure After Kernel Update

**Host:** Acer Aspire 16 (A16-51GM) — Ubuntu 26.04 LTS  
**Affected Kernel:** `7.0.0-48-generic`  
**Working Fallback Kernel:** `7.0.0-38-generic`  

## Symptom
After upgrading to Linux kernel `7.0.0-48-generic`, the server failed to mount the root filesystem during boot and dropped to the `(initramfs)` recovery shell. Rebooting and selecting the previous kernel (`7.0.0-38-generic`) under **Advanced options for Ubuntu** in GRUB booted normally.

## Root Cause
Because `7.0.0-38-generic` booted without errors, storage hardware and root filesystem integrity were ruled out. The failure was isolated to a missing/incomplete `initrd.img-7.0.0-48-generic` image.

Running `update-initramfs` manually revealed that `mkinitramfs` was exiting with status `1` due to orphaned hook scripts left inside `/usr/share/initramfs-tools/hooks/` from previously removed packages (`casper`, `mdadm`, `btrfs`, and `xfs`). Because those packages were no longer installed, their leftover hooks attempted to copy missing binaries into the boot image and aborted the build.

## Resolution

### 1. Boot into the previous working kernel
1. Restart the machine and hold **Shift** (or tap **Esc** on UEFI) to open the **GRUB** menu.
2. Select **Advanced options for Ubuntu** and boot into `7.0.0-38-generic`.

### 2. Reproduce the `initramfs` build error
Run `update-initramfs` manually for the failing kernel version to expose the exact script breaking the build:

```bash
sudo update-initramfs -c -k 7.0.0-48-generic
```

Output:
```text
update-initramfs: Generating /boot/initrd.img-7.0.0-48-generic
mkinitramfs: copy_file: binary '/usr/share/casper/casper-reconfigure' not found
E: /usr/share/initramfs-tools/hooks/casper failed with return 1.
update-initramfs: failed for /boot/initrd.img-7.0.0-48-generic with 1.
```

### 3. Audit `/usr/share/initramfs-tools/hooks/` for unowned scripts
Instead of discovering broken hooks one by one across failed builds, query `dpkg` to check package ownership for every file in the hooks directory:

```bash
dpkg -S /usr/share/initramfs-tools/hooks/*
```

Any file returning `no path found matching pattern` is an orphan left behind by an uninstalled package:
```text
dpkg-query: no path found matching pattern /usr/share/initramfs-tools/hooks/btrfs
dpkg-query: no path found matching pattern /usr/share/initramfs-tools/hooks/xfs
```

### 4. Remove the orphaned hook scripts
Delete all unowned hooks identified during the audit (`casper`, `mdadm`, `btrfs`, and `xfs`):

```bash
sudo rm -f /usr/share/initramfs-tools/hooks/casper
sudo rm -f /usr/share/initramfs-tools/hooks/mdadm
sudo rm -f /usr/share/initramfs-tools/hooks/btrfs
sudo rm -f /usr/share/initramfs-tools/hooks/xfs
```

### 5. Rebuild `initramfs`, finish package configuration, and update GRUB
```bash
sudo update-initramfs -c -k 7.0.0-48-generic
sudo dpkg --configure -a
sudo update-grub
```

### 6. Reboot and verify
```bash
sudo reboot
```
The server booted directly into `7.0.0-48-generic` without manual GRUB selection, and the `sure` Docker Compose stack started normally.

## Takeaways
* When a boot failure is isolated to a single kernel version in GRUB, check `/boot` free space and `update-initramfs` output before running filesystem repairs (`fsck`).
* Packages removed without `--purge` (or leftover live-installer packages like `casper`) can leave stale hooks in `/usr/share/initramfs-tools/hooks/` that silently break future kernel upgrades.
