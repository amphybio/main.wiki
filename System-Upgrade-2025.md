# AMPhyBio Laboratory's servers

## System specifications

- **Linux distribution:** Debian 12 "Bookworm", _no backports_
- **File system:** OpenZFS + NFS
- **Init system:** systemd
- **Network configuration:** Netplan + `systemd-networkd`
- **Firewall:** UFW (Universal Firewall)
- **Centralized logging:** `rsyslog`?
- **Automated backup:** ZFS snapshots `send`/`receive`

### Headnode (hb)

- **Remote system management:** Puppet?
- **Network proxying:** Nginx?
- **VPN:** WireGuard?
- **Web serving:** ???

### Computing nodes

- **GPU parallel computing:** CUDA

## Upgrade tasks

1. Format root file system
1. Install Debian
1. Set up network
1. Set up remote access (SSH)
1. Install essential tools
1. Set up users
1. Set up secondary disks