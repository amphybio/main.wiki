# AMPhyBio Laboratory's servers


## System specifications

- **Linux distribution:** Debian 12 "Bookworm", _no backports_
- **File system:** OpenZFS + NFS
- **Init system:** systemd
- **Network configuration:** Netplan + `systemd-networkd`
- **Firewall:** UFW (Universal Firewall)
- **Centralized logging:** rsyslog?
- **Automated backup:** ZFS snapshots `send`/`receive`

### Headnode (hb)
- **Remote system management:** Puppet?
- **Network proxying:** Nginx?
- **VPN:** WireGuard?
- **Web serving:** ???
- Git server
- JupyterLab

### Computing nodes
- BLAS, Boost, GNU Scientific Library, etc.
- CUDA, OpenCL, OpenMP, etc.
- Docker, Snap daemon
- X server

## User applications

### Basic tools
- at, htop
- curl, mosh, wget
- dtach, screen, tmux
- emacs, vim, VS Code
- fish, zsh
- git, subversion

### Computing
- compilers, "build essentials"
- LLM tools
- LibreOffice Calc?
- Maple
- ~Microsoft Excel~
- pip, pipx, venv, python-dev
- PyPy, Python 2, Cython
- R, Biobase, Rpy2, Reticulate


### Reporting
- Gnuplot
- Graphviz
- ImageMagick
- Jupyter nbconvert
- Knitr, R Markdown, Quarto
- Pandoc
- PDFtk, Poppler utils, QPDF
- TeX Live

### Others
- Chromium, Firefox
- PDF and image viewers

## Upgrade tasks

1. Format root file system
1. Install Debian
1. Set up network
1. Set up remote access (SSH)
1. Install essential tools
1. Set up users and credentials
1. Format and set up secondary disks
1. Install and configure system tools
1. Install and configure user applications
