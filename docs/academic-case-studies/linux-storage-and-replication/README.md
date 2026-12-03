# Linux Storage — RAID and LVM

Academic laboratory evidence · March–April 2026

Original Debian command outputs document software RAID and logical volume management. The logical volumes were intended for Linux and Windows iSCSI LUNs.

| Evidence | Observed result |
|---|---|
| mdadm_detail.txt | RAID1, 5.00 GiB, clean, 2 active, 0 failed |
| tp4-q1.txt | Two RAID5 arrays, 9.99 GiB each, clean, 3 active and 1 spare each |
| tp4-q2.txt | Two available logical volumes of 10.00 GiB in vg-iscsi |
| LAB3-Q1.txt | ext4 volume configured in fstab at /media/partage |

```mermaid
flowchart TD
 D[Virtual disks] --> R[Software RAID]
 R --> V[LVM storage]
 V --> L[Linux logical volume]
 V --> W[Windows logical volume]
```

Conceptual diagram: the source outputs do not establish the full physical extent mapping.

[Sanitized original output excerpts](evidence/raid-lvm.txt) · [Evidence boundaries](docs/validation.md)

DRBD replication, iSCSI target/initiator sessions and active mounts are not established by these files. NFS/ZFS are separately documented in the Proxmox team project. No new lab execution. Portfolio documentation AI-assisted.