# Upgrade e configuração básica dos sistemas do laboratório

Objetivo: configurar todas as máquinas do laboratório (servidores e PCs) com uma mesma versão atualizada do Linux para facilitar garantir a disponibilidade dos recursos computacionais e simplificar a seu gerenciamento. A distribuição escolhida foi o Debian Linux 12 "Bookworm" (stable).

## Etapas e tarefas

Como os PCs do lab e o do ICESP já estão configurados, **começaremos pelo Eve** para depois reproduzir as etapas de configuração no Antp:

1. Instalação do sistema (presencial)
    - [ ] Formatar sistema de arquivos
    - [ ] Instalar o Debian
    - [ ] Criar usuários para setup
    - [ ] Configurar rede
    - [ ] Configurar acesso SSH com senha

1. Configuração básica
    - [ ] Instalar conjunto mínimo de pacotes
    - [ ] Formatar e configurar storage
    - [ ] Criar usuários para todos
    - [ ] Configura acesso SSH com chave pública
    - [ ] 

1. Aplicações do sistema
    - [ ] Firewall

1. Aplicações dos usuários
   - [ ] CUDA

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
- LibreOffice Calc
- Maple
- pip, pipx, venv, python-dev
- PyPy, Python 2, Cython
- R, Biobase, Rpy2, Reticulate
- Sage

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

