# Evidence boundaries

The historical outputs establish array health and logical volume existence, not failure/rebuild testing, DRBD synchronization or iSCSI sessions. The fstab entry demonstrates configuration, not an active mount.

For further verification in an authorized lab, retrieve drbdadm status, targetcli ls, iscsiadm -m session, findmnt, pvs, vgs and lvs results. Do not make destructive RAID, partition or LVM changes on a live machine.
