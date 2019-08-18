**Contents:** [Hardware](#hardware-specifications), [OS](#operating-system)
***

# Hardware specifications

# Operating system

# Motd
## Mensagem de boas-vidas customizada

`/etc/motd`
`/etc/update-motd.d/90-updates-available-custom`

- Link para o Slack
- Mensagens de manutenção do sistema apenas para administradores
- Supressão de informações irrelevantes da Canonical, controlada pelo bit de execução dos arquivos em `/etc/update-motd.d`:
```    
# ls -l /etc/update-motd.d
-rwxr-xr-x 1 root root 1220 abr  9 08:10 00-header
-rw-r--r-- 1 root root 1157 abr  9 08:10 10-help-text
lrwxrwxrwx 1 root root   46 ago  1 17:59 50-landscape-sysinfo -> /usr/share/landscape/landscape-sysinfo.wrapper
-rw-r--r-- 1 root root 4264 ago 20 10:44 50-motd-news
-rwxr-xr-x 1 root root  604 mar 21 14:20 80-esm
-rw-r--r-- 1 root root 3017 mar 21 14:20 80-livepatch
-rw-r--r-- 1 root root   97 ago  1 23:46 90-updates-available
-rwxr-xr-x 1 root root  132 ago  2 00:39 90-updates-available-custom
-rwxr-xr-x 1 root root  299 mai 18  2017 91-release-upgrade
-rwxr-xr-x 1 root root  129 jun 27 04:58 95-hwe-eol
-rwxr-xr-x 1 root root  106 ago  2 00:52 97-overlayroot
-rwxr-xr-x 1 root root  142 jun 27 04:58 98-fsck-at-reboot
-rwxr-xr-x 1 root root  144 jun 27 04:58 98-reboot-required
```

## Frase do dia

`/etc/skel/.profile`

- Fortunes do Tux (usuários podem desativar)
# Recursos
## Quotas de espaço em disco

`/etc/adduser.conf`
`/etc/fstab`

- Soft limit de 1TB e hard limit de 2TB na partição `/home` (±3TB de capacidade), usando como modelo para novos usuários o usuário `root`
        Nota: foi estabelecido um limite generoso para uso de espaço apenas para evitar que um usuário acidentalmente esgote todo o espaço em disco e torne o sistema inutilizável ou provoque erros em tarefas sendo executadas por outros usuários.
# Rede
## Endereços IP

`/etc/netplan/01-netcfg.yaml`

- IP fixo cedido pela USP: 143.107.58.80 (gateway 143.107.58.1)
- [Servidores DNS da USP](https://dnssec.usp.br/operacao/recursivos-para-comunidade-usp/): 143.107.253.3, 143.107.51.2
## Acesso remoto

`/etc/ssh/sshd_config`

- Porta 80 como alternativa para SSH
# Segurança
## Repositórios e atualizações de segurança

`/etc/apt/sources.list`

- Unattended upgrades?
## Bloqueio de tentativas de invasão via SSH

`/etc/fail2ban/jail.local`

- Usuários são bloquados por uma hora se tentarem a senha errada 10 vezes consecutivas
- Usuário `root` tem acesso proibido por padrão
## Comandos que requerem privilégios de administrador

`/etc/sudoers`
`/usr/local/bin/pkg`

- Pequeno programa `pkg` com comando `install` que permite a alguns usuários instalar novos pacotes (mas não permite atualizar ou remover pacotes)
# Software

Lista de programas instalados:

- Ferramentas de programação
    - “C toolkit”
        - gcc
        - gdm
        - make
    - KNIME
        - imagej plugin
    - ImageJ
    - Maple
    - Python
        - scipy
        - rpy2
    - R
        - Bioconductor
        - RStudio Server
- Utilitários
    - Acesso remoto
        - mosh
        - ssh-server
        - RStudio Server
    - Editores
        - emacs
        - nano
        - vim
    - Persistência de sessão
        - dtach
        - screen
        - tmux