# Project 4: Disk Partitioning and Logical Volume Management (LVM) Setup

**Name:** Sampriti
**System:** Ubuntu 24.04 LTS (virtual machine)
**User:** sampriti@ubuntu

## Project Statement

Design and configure a disk partitioning scheme using fdisk and implement
Logical Volume Management (LVM). The project includes creating and extending
Logical Volumes (LVs) while ensuring data integrity during storage changes.

## Key Aspects Covered

- Partition disks using fdisk.
- Implement Logical Volume Manager (LVM) for flexible storage.
- Extend logical volumes and resize the filesystem online.
- Ensure data integrity during storage operations (SHA-256 checksum
  verified before and after extension, plus e2fsck filesystem check).

## Setup Used

| Item | Value |
|---|---|
| Virtual disk attached | /dev/sdb (2 GiB) |
| Partitions | /dev/sdb1 = 1 GiB, /dev/sdb2 = 1023 MiB (type 8e, Linux LVM) |
| Physical Volumes | /dev/sdb1, /dev/sdb2 |
| Volume Group | vg_data (1.99 GiB total) |
| Logical Volume | lv_data, 512 MiB -> extended to 768 MiB |
| Filesystem | ext4, mounted at /mnt/lv_data |

## Steps Performed

### 1. Set Up the Environment
Attached a 2 GiB virtual disk to the Ubuntu VM and identified it with
`lsblk` and `sudo fdisk -l`. The new disk appeared as `/dev/sdb`.

### 2. Create Disk Partitions and LVM Setup
- Partitioned /dev/sdb with `sudo fdisk /dev/sdb`: two primary partitions,
  partition type changed to **8e (Linux LVM)** for both.
- `sudo pvcreate /dev/sdb1 /dev/sdb2` — created Physical Volumes.
- `sudo vgcreate vg_data /dev/sdb1 /dev/sdb2` — created Volume Group.
- `sudo lvcreate -L 512M -n lv_data vg_data` — created Logical Volume.
- `sudo mkfs.ext4 /dev/vg_data/lv_data` — created ext4 filesystem.
- `sudo mount /dev/vg_data/lv_data /mnt/lv_data` — mounted it.

### 3. Extend and Manage LVM
- Wrote a test file and recorded its SHA-256 checksum.
- `sudo lvextend -L +256M /dev/vg_data/lv_data` — LV grown 512M -> 768M.
- `sudo resize2fs /dev/vg_data/lv_data` — ext4 grown online, no unmount.
- `df -h` confirmed the new size (492M -> 742M usable).

### 4. Test and Validate
- Checksum after extension matched the checksum before extension exactly,
  so no data was lost or changed during resizing.
- `sudo e2fsck -f /dev/vg_data/lv_data` reported a clean filesystem.
- Final `vgs` / `lvs` output shows vg_data with 1.24 GiB still free,
  so the LV can be extended again later without repartitioning.

## How to Run

```bash
chmod +x scripts/*.sh
./scripts/01_partition_and_lvm_setup.sh   # partitioning + PV/VG/LV + mount
./scripts/02_extend_and_validate.sh       # extend + resize + integrity check
```

> Warning: script 01 wipes the disk given in the `DISK` variable
> (default `/dev/sdb`). Confirm the device name with `lsblk` first.

## Files in This Project

```
Project4_LVM_Sampriti/
|-- README.md                     <- this file
|-- Project4_LVM_Report.pdf       <- project report with output windows
|-- output_log.txt                <- full terminal session log
|-- scripts/
|   |-- 01_partition_and_lvm_setup.sh
|   `-- 02_extend_and_validate.sh
`-- outputs/
    |-- 01_disk_and_partition.png
    |-- 02_lvm_setup.png
    |-- 03_extend_lv.png
    `-- 04_validate.png
```

## Conclusion

LVM separates the physical disk layout from the volumes the system
actually uses. Because of that, lv_data could be extended from 512 MiB
to 768 MiB while mounted, with the filesystem resized online and the
data verified unchanged by checksum. The remaining free space in
vg_data can be given to this or a new LV at any time, which is exactly
the flexibility LVM is meant to provide.

