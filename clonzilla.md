# jupiter: Clonezilla carbon-copy backup + restore plan (pre-Omarchy wipe)

## Context

`jupiter` (Ubuntu 26.04) is about to have its main drive wiped to install Omarchy. Before that happens, the user wants a true bit-level "carbon copy" of the current Ubuntu install via Clonezilla — separate from and in addition to the existing Timeshift (OS/config) + restic (home dir) backups already running to the Io drive (see prior memory) — so there's a bootable fallback image if Omarchy doesn't work out, not just a data/config restore.

Two pieces of hardware are involved:
- A newly-attached **250GB WD SATA drive** (`/dev/sdc`) that needs to be wiped and prepped as the Clonezilla image repository.
- The existing **SanDisk Cruzer Glide USB stick** (`/dev/sdd`, currently holding the Ubuntu 26.04 installer ISO) will be overwritten to become the bootable Clonezilla Live USB.

**Key complication discovered during analysis:** jupiter's root partition is LUKS-encrypted (`nvme0n1p3`, 1.86TB) with LVM inside it. Clonezilla can't see inside an unopened LUKS container, so its default whole-disk `dd` fallback would try to image the full 1.86TB raw partition (encrypted zero-blocks don't compress) — far more than the 232GB WD drive can hold. The fix, confirmed with the user: **unlock the LUKS container and activate LVM during the Clonezilla session**, so Clonezilla images the actual ext4 filesystem (partclone, used-space only, ~60-80GB compressed) instead of the raw encrypted container. This is a well-established Clonezilla technique for encrypted/LVM root setups. It means restore has a few extra manual steps (recreate the LUKS container + LVM structure before restoring the filesystem into it) — fully scripted below.

## Current system snapshot (confirmed via `lsblk`/`fstab`/`crypttab`, no changes made)

- Host: **jupiter**, Ubuntu 26.04 LTS, **UEFI boot, Secure Boot enabled**.
- Root disk: `/dev/nvme0n1` (Samsung 970 EVO Plus 2TB), GPT:
  - `nvme0n1p1` — 1.05GB, vfat, `/boot/efi` (UUID `A8DF-094E`)
  - `nvme0n1p2` — 2GB, ext4, `/boot` (UUID `7e72872b-2311-46c9-8446-efec62150bc6`)
  - `nvme0n1p3` — 1.86TB, LUKS (UUID `6766c105-cbe3-4b66-9453-d8878cb6078d`) → `dm_crypt-0` → LVM PV → VG `ubuntu-vg` → LV `ubuntu-lv`, ext4 root, mounted `/` (fs UUID `a363ee4f-4070-463d-867d-d3d7b6f8d4eb`), **56GB used of 1.8TB**
  - Swap: `/swap.img`, an 8GB swapfile inside root — not a partition, nothing to image separately
- Backup target: `/dev/sdc`, WD 232.8GB SATA (`WDC WD2500AAJS-75M0A0`, serial `WD-WMAV2HW24618`). Currently has a bare ext4 partition labeled `jupiter-backup` mounted at `/mnt/backup` (created earlier today, empty apart from `lost+found`, **not** in `/etc/fstab`) — this gets fully wiped and redone.
- Clonezilla USB: `/dev/sdd`, SanDisk Cruzer Glide 119GB (USB), currently the Ubuntu 26.04 installer ISO — will be overwritten.
- Untouched by this plan: Io (`/dev/sda`, Timeshift + restic target) and Hyper Disk (`/dev/sdb`, media server — never touch).
- Current Clonezilla Live stable: **3.1.0-22** (amd64, Ubuntu-based build — Ubuntu-based Clonezilla builds have shipped a signed shim for UEFI Secure Boot since 2013, so it should boot as-is; if it doesn't, temporarily disable Secure Boot in BIOS/UEFI setup as a fallback, then re-enable after).

## Part A — Wipe and prepare the WD backup drive (`/dev/sdc`)

```bash
# unmount the current ad-hoc partition
sudo umount /mnt/backup

# wipe all filesystem/partition-table signatures, then zap the GPT/MBR structures
sudo wipefs -a /dev/sdc
sudo sgdisk --zap-all /dev/sdc

# create a fresh GPT with one partition spanning the disk
sudo parted -s /dev/sdc mklabel gpt
sudo parted -s /dev/sdc mkpart primary ext4 0% 100%

# format and label
sudo mkfs.ext4 -L jupiter-cz-backup /dev/sdc1

# mount for a sanity check (this manual mount is only for verification —
# Clonezilla Live will mount it itself when booted; no fstab entry needed
# for an occasional-use external backup drive)
sudo mkdir -p /mnt/backup
sudo mount /dev/sdc1 /mnt/backup
df -h /mnt/backup
sudo umount /mnt/backup
```

## Part B — Build the Clonezilla Live USB (`/dev/sdd`)

```bash
# download the current stable amd64 ISO
cd ~/Downloads
curl -LO https://sourceforge.net/projects/clonezilla/files/clonezilla_live_stable/3.1.0-22/clonezilla-live-3.1.0-22-amd64.iso/download
mv download clonezilla-live-3.1.0-22-amd64.iso   # curl -L follows to the real filename oddly; rename if needed

# confirm sdd is still the Cruzer Glide before writing (destructive - double check the device name)
lsblk -o NAME,SIZE,MODEL,TRAN /dev/sdd

# unmount any auto-mounted partitions from the old ISO content first
sudo umount /dev/sdd* 2>/dev/null

# write the ISO directly (it's a hybrid ISO, no separate partitioning needed)
sudo dd if=~/Downloads/clonezilla-live-3.1.0-22-amd64.iso of=/dev/sdd bs=4M status=progress oflag=sync
sync
```

## Part C — Run the backup (boot from the Clonezilla USB)

1. Reboot, attach both the WD backup drive and the Clonezilla USB, and use the boot-menu key (commonly F12/F11/Esc/Del — check your board) to boot from the USB.
2. At the Clonezilla boot menu pick **"Clonezilla live"**, then default keymap/language prompts, then **"Start_Clonezilla"**.
3. At the first Clonezilla menu, choose **`device-image`**, then **`local_dev`** as the repository, select the WD drive's partition (`jupiter-cz-backup`) when prompted — Clonezilla mounts it at `/home/partimag`.
4. Before running the save wizard, switch to a free console (**Alt+F2**, log in as `root`, no password) and unlock LUKS + activate LVM + capture the metadata Clonezilla can't image on its own:

```bash
cryptsetup luksOpen /dev/nvme0n1p3 ubuntu-crypt
# enter your LUKS passphrase

vgchange -ay
lvs   # confirm you see ubuntu-vg/ubuntu-lv, now exposed at /dev/mapper/ubuntu--vg-ubuntu--lv

# back up the exact GPT partition table
sgdisk --backup=/home/partimag/jupiter-nvme0n1-parttable.bin /dev/nvme0n1

# back up the LUKS header (lets restore reuse the original passphrase/keyslots)
cryptsetup luksHeaderBackup /dev/nvme0n1p3 --header-backup-file /home/partimag/jupiter-luks-header.img
```

   Nothing here writes to the original disk — `luksOpen`/`vgchange -ay` only activate existing structures, and the two backup files land on the WD drive. Switch back with **Alt+F1**.

5. In the Clonezilla wizard: **Expert mode** → **`saveparts`** (not `savedisk` — we're picking specific partitions, not the raw disk). Select:
   - `nvme0n1p1` (EFI)
   - `nvme0n1p2` (/boot)
   - `/dev/mapper/ubuntu--vg-ubuntu--lv` (root LV, now visible since it's activated)

   Do **not** select `nvme0n1p3` itself — that's the still-1.86TB raw LUKS container; imaging it defeats the whole point.

6. Name the image, e.g. `jupiter-full-20260824`. Keep default compression. When prompted, enable the **"check the saved image"** option (don't skip it) so Clonezilla verifies the image integrity immediately after saving. Choose "poweroff" as the post-job action.
7. Confirm and let it run (56GB of actual data over SATA — expect well under an hour).

## Part D — Verify before doing anything destructive

- Confirm Clonezilla's own post-save image check passed (it reports pass/fail at the end).
- Boot back into Ubuntu normally (unlocking LUKS at boot as usual — nothing on the original disk was modified), mount the WD drive, and spot-check `/mnt/backup/jupiter-full-20260824/` contains the partclone image files for all three partitions plus `jupiter-nvme0n1-parttable.bin` and `jupiter-luks-header.img`, with plausible sizes (tens of GB total, not near-empty).
- Optional but recommended given how much rides on this: if you have any spare machine or can spin up a VM, do a full test-restore (Part E) there before wiping jupiter, to confirm the image actually boots.
- Cheap extra insurance: trigger a fresh Timeshift snapshot and let the nightly restic run complete (or run it manually) before starting the Omarchy install, so both backup systems are current at the same point in time.

## Part E — Restoration procedure (if the Omarchy install needs to be rolled back)

Boot the Clonezilla USB again with the WD backup drive and target disk (same or replacement drive, same size or larger) attached.

1. Alt+F2 shell — recreate the partition table, LUKS container (from the saved header, so the original passphrase works), and LVM structure:

```bash
# DESTROYS all data on the target disk — confirm the device name first
sgdisk --load-backup=/home/partimag/jupiter-nvme0n1-parttable.bin /dev/nvme0n1
partprobe /dev/nvme0n1

cryptsetup luksHeaderRestore /dev/nvme0n1p3 --header-backup-file /home/partimag/jupiter-luks-header.img
cryptsetup luksOpen /dev/nvme0n1p3 ubuntu-crypt

pvcreate /dev/mapper/ubuntu-crypt
vgcreate ubuntu-vg /dev/mapper/ubuntu-crypt
lvcreate -l 100%FREE -n ubuntu-lv ubuntu-vg
```

2. Alt+F1 back to the wizard → `device-image` → `local_dev` → select the WD backup partition → **Expert mode** → **`restoreparts`** → select the `jupiter-full-20260824` image, mapping each saved partition image to its target:
   - EFI image → `/dev/nvme0n1p1`
   - /boot image → `/dev/nvme0n1p2`
   - root LV image → `/dev/mapper/ubuntu--vg-ubuntu--lv`

3. After the restore finishes, Alt+F2 shell — fix up the one thing that won't auto-match: the original `/etc/fstab` pins root to a very specific `/dev/disk/by-id/dm-uuid-LVM-...` path tied to the *original* LV's internal LVM UUID, which a freshly `lvcreate`d LV won't reproduce (the /boot and EFI UUID-based fstab lines are fine — partclone restores the original filesystem UUIDs). Chroot in and repoint that one line, then regenerate initramfs/grub as a safety net:

```bash
mount /dev/mapper/ubuntu--vg-ubuntu--lv /mnt
mount /dev/nvme0n1p2 /mnt/boot
mount /dev/nvme0n1p1 /mnt/boot/efi
for d in dev proc sys run; do mount --bind /$d /mnt/$d; done
chroot /mnt /bin/bash

# inside chroot: edit /etc/fstab, change the root line to:
#   /dev/mapper/ubuntu--vg-ubuntu--lv / ext4 defaults 0 1
# (stable, name-based — doesn't depend on the new LV's internal UUID)

update-initramfs -u -k all
update-grub
grub-install /dev/nvme0n1
exit
```

4. Reboot, remove the USB. It should come up exactly as it was at backup time, prompting for the same LUKS passphrase as before.

## Notes / things that could go wrong

- If the Clonezilla USB fails to boot with Secure Boot enabled (shouldn't happen with the Ubuntu-based build, but boards vary), disable Secure Boot in firmware setup, boot, then re-enable afterward if desired.
- The LUKS-unlock/`vgchange` steps are read-only-safe on the original disk — repeatable without risk if something goes wrong mid-session, just start over from Part C step 4.
- This plan is independent of the existing Timeshift/restic setup on Io — leave that running as-is; it's a second, complementary safety net (faster to restore individual files/configs, but not a bootable image).
