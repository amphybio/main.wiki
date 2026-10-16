**Tópicos:**
[Hardware](#especificações-de-hardware),
[SO](#sistema-operacional),
[Usuários](#usuários),
[Rede](#configurações-de-rede),
[Segurança](#configurações-de-segurança),
[Diversos](#diversos),
[Lista de softwares](#lista-de-softwares-instalados)
***

# Especificações de hardware

## Eve
| Componente       | Interface/Capacidade | Instalado | Modelo |
|------------------|----------------------|-----------|--------|
| Servidor         | - | - | Customizado |
| Placa-mãe        | - | - | Supermicro X11DPi-N(T) ([specs](https://www.supermicro.com/en/products/motherboard/x11dpi-n), [manual](https://www.supermicro.com/manuals/motherboard/C620/MNL-1773.pdf)) |
| CPU              | 2 x 2nd Gen Intel Xeon Scalable, 28 cores | 1 x 10 cores (20 threads), 2.2 GHz | Intel Xeon Silver 4114 ([specs](https://ark.intel.com/content/www/us/en/ark/products/123550/intel-xeon-silver-4114-processor-13-75m-cache-2-20-ghz.html)) |
| GPU              | 4 PCIe 3.0 x16 + 2 PCIe 3.0 x8 | 1 x Nvidia | GeForce GTX 770 |
| RAM              | 16 x 64 GiB (RDIMM) ou 128 GiB (LRDIMM), DDR4 2933 MHz, ECC | 2 x 16 GiB, RDIMM, DDR4 2666 MHz | Samsung M393A2K40BB2-CTD |  
| NVMe             | PCI. 3.0 x4, M.2 22110/2280/2260 | M.2 2280 1 TB | Kingston SNV2S1000G |
| SATA             | 14 x SATA3 | 1 x HDD 3 TB | Seagate SkyHawk ST3000VX010-2E31 |

## Antp

| Componente       | Interface/Capacidade | Instalado | Modelo |
|------------------|----------------------|-----------|--------|
| Servidor         | - | - | Dell PowerEdge R7525 ([specs/manual](https://i.dell.com/sites/csdocuments/Product_Docs/pt/br/PowerEdge-R7525-Spec-Sheet.pdf)) |
| Placa-mãe        | - | - | Dell 0H3K7P |
| CPU              | 2 x 2nd or 3rd Gen AMD EPYC, 128 cores | 1 x 24 cores (48 threads), 3.9 GHz | AMD EPYC 7402 ([specs](https://www.amd.com/en/support/downloads/drivers.html/processors/epyc/epyc-7002-series/amd-epyc-7402.html))|
| GPU              | 3 x 300 W (DW) ou 6 x 75 W (SW) | 3 x Nvidia | A30 PCIe 24GB |
| RAM              | 32 x 64 GiB (RDIMM) ou 128 GiB (LRDIMM), DDR4 3200 MHz, ECC | 16 x 8 GiB, RDIMM, DDR4 3200 MHz | Samsung M393A1K43DB2-CWE |
| NVMe (outras interfaces?) | PCIe 4.0 x?, U.2? 2.5 pol. (22110/2280/2260?), **960 GB ou 1.6 TB**–15.36 TB | nenhum | - |
| SATA             | 24 x SATA3, 1–10 TB | 1 x SSD 480G B + 4 x HDD 2 TB (RAID?) | Micron 5300 Pro MTFDDAK480TDS, Seagate Barracuda ST2000DM008 |
| SAS? |

## Desktops

| Componente       | Interface/Capacidade | Instalado | Modelo |
|------------------|----------------------|-----------|--------|
| Placa-mãe        | - | - | Gigabyte GA-H81M-S2PH ([specs](https://www.gigabyte.com/br/Motherboard/GA-H81M-S2PH-rev-10/sp)) |
| CPU              | 1 x Intel H81 Express Chipset | 1 x 4 cores (4 threads), 3.2 GHz | Intel Core i5-4460 ([specs](https://www.intel.com/content/www/us/en/products/sku/80817/intel-core-i54460-processor-6m-cache-up-to-3-40-ghz/specifications.html))|
| RAM              | 2 x 8 GiB (UDIMM), DDR3 1600 MHz | 1 x 8 GiB DDR3 1600 MHz | **???** |
| SATA             | 2 x SATA3 + 2 x SATA2 | 1 x HDD **??? GB** | **???** |

## Armazenamento

HOST|NAME|TYPE|TRAN|SIZE|MODEL|STATE|MOUNTPOINTS|PARTTYPENAME|FSTYPE|LABEL|UUID|PARTUUID
-|-|-|-|-|-|-|-|-|-|-|-|-
hb|sda|disk|sata|111,8G|ADATA SU650|running||||||
hb|sdb|disk|sata|931,5G|ST1000DM003-1ER162|running||||||
eve|sda|disk|sata|2,7T|ST3000VX010-2E3166|running|/mnt/backup||ext4||13e4ca53-2628-49a4-b587-21c2b41c7c8b|
eve|nvme0n1|disk|nvme|931,5G|KINGSTON SNV2S1000G|live||||||
antp|sda|disk|sata|447,1G|MTFDDAK480TDS|running||||||
antp|sdb|disk|sata|1,8T|ST2000DM008-2UB102|running|/mnt/disk2||ext4||ca814f06-ebc6-4f60-af84-d37f7d7d0e3d|
antp|sdc|disk|sata|1,8T|ST2000DM008-2UB102|running||||||
antp|sdd|disk|sata|1,8T|ST2000DM008-2UB102|running|/mnt/disk1||ext4||0f4246f4-7aec-4dbf-bf52-87e613a7cdcf|
antp|sde|disk|sata|1,8T|ST2000DM008-2UB102|running|/mnt/disk3||ext4||d792c27b-d71e-42b6-97e3-1b734823137c|

# Configurações de rede

## Endereços IP

| Máquina | Linux Device | Endereço MAC        | Endereço IP     | Tipo    | Porta |
|---------|--------------|---------------------|-----------------|---------|-------|
| Hb      | `enp2s0`     | `FC:AA:14:F4:EE:8B` | `172.16.10.5`   | local   | superior (onboard)  |
| Hb      | `enp5s0`     | `18:D6:C7:03:52:B3` | `143.107.58.81` | público | inferior (offboard) |
| Eve     | `eno0`       | `0C:C4:7A:F9:93:B0` | `172.16.10.6`   | local   | superior |
| Eve     | `enp181s0f1` | `0C:C4:7A:F9:93:B1` | `143.107.58.80` | público | inferior |
| Antp    | `eno1`       | `CC:48:3A:2A:C0:AA` | `172.16.10.7`   | local   | ??? |
| Antp    | `eno2`       | `CC:48:3A:2A:C0:AB` | não configurado |         | ??? |

[Servidores DNS da USP](https://dnssec.usp.br/operacao/recursivos-para-comunidade-usp/): `143.107.253.3`, `143.107.51.2`

`/etc/netplan/01-netcfg.yaml`


## Acesso remoto

`/etc/ssh/sshd_config`

- Porta 80 como alternativa para SSH


# Sistema operacional

Ubuntu Server 18.04 LTS (long-term support) com suporte [até abril de 2023](https://wiki.ubuntu.com/BionicBeaver/ReleaseNotes).

Documentação: [[https://help.ubuntu.com/18.04/serverguide]]


# Usuários

**Subtópicos:**
[Gerenciamento](#gerenciamento),
[Permissões](#permissões),
[Recursos](#recursos-de-hardware)

O Ubuntu utiliza o sistema de usuários padrão do Linux, com comandos derivados do Debian como `adduser` e `deluser` para gerenciá-los. Acesso a arquivos e recursos do sistema são controlados por permissões de arquivo, grupos e pela ferramenta `sudo`.

## Gerenciamento

### Adicionar um usuário – [`adduser.conf`](https://github.com/amphybio/sysadmin/blob/master/each-server/adduser.conf)
Um administrador (usuário no grupo `sudo`) precisa executar o comando:
```
$ sudo adduser <username>
```
O programa mostrará uma série de _prompts_ para inserir as informações do novo usuário. Observações:
* O nome de usuário pode ser qualquer sequência iniciada com uma letra (minúscula, sem acentos ou cedilhas), seguida por letras, dígitos, pontos (`.`), traços (`-`) e _underlines_ (`_`). [[sysadmin/commit/a92a15a](https://github.com/amphybio/sysadmin/commit/a92a15a)]
* Se o usuário não estiver presente para inserir sua senha, criar e anotar uma senha aleatória*.
* Os campos "Room Number", "Work Phone" e "Home Phone" podem ser deixados em branco.
* No quinto e último campo, "Others", **inserir um endereço de e-mail** do usuário.

(*) Enviar a senha para o usuário e pedir para ele substituí-la após o primeiro login usando o comando `passwd`.

### Remover um usuário – [`deluser.conf`](https://github.com/amphybio/sysadmin/blob/master/each-server/deluser.conf)
Executar o comando:
```
$ sudo deluser <username>
```
Por padrão, o diretório principal do usuário (`/home/<username>`) é removido após ser feito um backup dos arquivos para `/home/.backup/`. [[sysadmin/commit/7a076ac](https://github.com/amphybio/sysadmin/commit/7a076ac)]

### Trocar uma senha perdida
Se um usuário perder sua senha, um administrador deve executar este comando para definir uma nova:
```
$ sudo passwd <username>
```

### Referências

* Ubuntu Server Guide – [User Management](https://help.ubuntu.com/18.04/serverguide/user-management.html)
* _Debian Administrator's Handbook_ – [User and Group Databases](https://www.debian.org/doc/manuals/debian-handbook/sect.user-group-databases.en.html) ([português](https://www.debian.org/doc/manuals/debian-handbook/sect.user-group-databases.pt-br.html)) e [Creating Accounts](https://www.debian.org/doc/manuals/debian-handbook/sect.creating-accounts.en.html) ([português](https://www.debian.org/doc/manuals/debian-handbook/sect.creating-accounts.pt-br.html))
* Debian Wiki – [UsersAndGroups](https://wiki.debian.org/UsersAndGroups)

## Permissões

Os sistemas Unix controlam as permissões de acessos a arquivos, de execução de programas e de utilização de recursos do sistema (ex.: rede) por meio do identificador de usuário (UID) e o de grupo de usuários (GID). Todo processo está associado a um UID e um GID, geralmente pertencentes ao usuário que o iniciou. Além disso, todo arquivo ou diretório é de propriedade de um usuário e um grupo, além de possuir bits de permissão que habilitam seu acesso, modificação e execução por terceiros.

Em distribuições derivadas do Debian (ex.: Ubuntu) por padrão, usuários são atribuídos a um grupo próprio com o mesmo nome, mas podem ser adicionados a grupos extras. No Ubuntu, especificamente, o superusuário `root` (que tem permissão para fazer qualquer coisa no sistema) está desativado, o que significa que não é possível fazer login diretamente como `root` ou usando o comando `su`. No lugar disso, para executar tarefas que necessitam de privilégios de administrador, utiliza-se o comando `sudo`.

### Permissão para instalar programas ([`sudoers`](https://manpages.ubuntu.com/manpages/bionic/en/man5/sudoers.5.html))
Um usuário no grupo `sudo` consegue instalar programas e outros pacotes usando o comando `apt`. Uma alternativa para permitir que o usuário faça o mesmo sem ter acesso a todo o sistema é adicioná-lo a uma lista de permissão para execução de um comando específico. Como o comando `apt` pode ser perigoso —principalmente para pessoas inexperientes—, temos um script chamado [**`pkg`**](https://github.com/amphybio/sysadmin/blob/master/each-server/bin/pkg) que implementa uma versão restrita do `apt`, executando a instalação de pacotes mas não a desinstalação por exemplo. [[sysadmin/commit/30e3243](https://github.com/amphybio/sysadmin/commit/30e3243)]

Um administrador **deve utilizar o comando `sudo visudo`** para adicionar o usuário à lista `INSTALL` do arquivo [`/etc/sudoers`](https://github.com/amphybio/sysadmin/blob/master/each-server/sudoers):

> `User_Alias INSTALL = fulano, ciclano,`**`beltrano`**

Isto feito, o usuário "`beltrano`" conseguirá instalar pacotes usando o comando `pkg` da mesma forma que o `apt`:
```
$ sudo pkg install <package>...
```

### Permissão para executar comandos como superusuário (`root`)
Para poder executar comandos como superusuário usando `sudo`, é preciso fazer parte do grupo também chamado `sudo`. Um administrador pode adicionar um novo usuário ao grupo com o comando:
```
$ sudo adduser <username> sudo
```
Da mesma forma, para retirar os privilégios de administrador de um usuário usa-se:
```
$ sudo deluser <username> sudo
```

### Referências

* Wikipédia – [Identificador de usuário](https://pt.wikipedia.org/wiki/Identificador_de_usu%C3%A1rio)
* Linux Journey – [Permissions](https://linuxjourney.com/lesson/file-permissions)
* Ubuntu Community Wiki – [RootSudo](https://help.ubuntu.com/community/RootSudo) e [Sudoers](https://help.ubuntu.com/community/Sudoers)

## Recursos de hardware

`cgroups` e `quota` são ferramentas do kernel Linux que permitem controlar recursos de hardware utilizados por usuário, grupo de usuários ou "projeto". Por exemplo, `cgroups` pode limitar o uso de CPU e memória RAM; `quota`, de espaço em disco.

### Cotas de espaço em disco ([`quota`](https://manpages.ubuntu.com/manpages/bionic/en/man1/quota.1.html))

A partição de disco que contém o diretório `/home/`, onde ficam os arquivos dos usuários, possui 2.6 TB de espaço. Para evitar que um usuário acidentalmente esgote todo o espaço, o que poderia provocar erros em tarefas sendo executadas por outros usuários ou até mesmo **impedir o login no sistema**, foi estabelecido uma cota de usuário (_usrquota_) de 2.0 TB. Um _soft limit_ de 1.0 TB faz com que sejamos alertados caso utilizemos espaço acima deste nível.

A cota de um novo usuário é configurada de forma automática quando ele é criando pelo comando `adduser`, usando como modelo a cota do usuário `root`. Os arquivos de configuração que habilitam esses mecanismos são o `/etc/fstab` e o `/etc/adduser.conf`. [[sysadmin/commit/a2d44af](https://github.com/amphybio/sysadmin/commit/a2d44af)]

### Referências

- Tutorial – [How To Set Filesystem Quotas on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-set-filesystem-quotas-on-ubuntu-18-04)
- ArchWiki – [Disk quota](https://wiki.archlinux.org/index.php/Disk_quota)
- _Storage Administration Guide_ (RHEL) – [Configuring Disk Quotas](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disk-quotas) e [Managing Disk Quotas](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/s1-disk-quotas-managing)
- Ubuntu Manpages – [`quotactl(2)`](https://manpages.ubuntu.com/manpages/bionic/en/man2/quotactl.2.html)`


# Configurações de segurança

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


# Diversos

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
