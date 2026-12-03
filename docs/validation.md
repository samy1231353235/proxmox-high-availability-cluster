# Validation checklist (reconstructed)

Use a disposable authorized lab and appropriate backups.

1. Check each node: `pveversion`, `pvecm status`, `pvesm status`.
2. Verify separate management/storage connectivity and shared storage access.
3. Verify VM disk placement with `qm config 101`, `qm config 102`, `qm config 103`.
4. Verify HA policy and status: `ha-manager rules config`, `ha-manager status`.
5. From the controller, verify Ansible connectivity and run the example playbooks.
6. Check Apache HTTP response and `systemctl is-active mariadb`.
7. For a planned fault test in this isolated lab, record the initial timestamp, maintain console access, and verify quorum and service recovery.
8. Verify final VM placement after restoring the node; record recovery time independently.

Historical report confirms the failover and recovery; it does not establish an exact RTO or RPO.