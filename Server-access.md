AMPhyBio Lab has a dedicated server physically located at EACH campus and accessible through the Internet via its fixed IP address: `143.107.58.80`. It may be used for remote work and computationally intensive tasks. The **main access method is via a Secure Shell (SSH)** terminal connection, but others (ex.: RStudio Server or JupyterLab using a web browser) may be set up if necessary. GUI applications can be run with X forwarding over SSH.

# Account creation
1. Choose a username you like;
2. Ask any [sysadmin team](https://github.com/orgs/amphybio/teams/sysadmin/members) member to create an account for you;
3. If the account is created with a random password, log in for the first time and change the password with the command:
```
$ passwd
```

# SSH access
The most recent versions of all major operating systems come with the OpenSSH Client pre-installed by default —including Windows, in which it just needs to [be enabled](https://winaero.com/blog/enable-openssh-client-windows-10/). To connect to the server, open a terminal window and use the `ssh` command with **your server's username** and the IP address as follows:
```
$ ssh username@143.107.58.80
```

You'll be prompted for your password. If the connection is refused over the standard TCP port 22 (as may happen in some networks behind firewalls ―_Icesp, I'm looking at you!_ 🧐), try the command with the alternative port 80:
```
$ ssh -p 80 username@143.107.58.80
```

See the [[SSH]] article for more information.

# File transfer
You can transfer files to and from the server with the `scp` command. It's used in the same way as the `cp` command for copying files locally:
``` 
$ scp <source-file> <destination-file-or-directory>
```

For example, to transfer a file `script.py` from the working directory to your home directory at the server, call *in the local machine*:
```
$ scp script.py username@143.107.58.80:script.py
```

As with the `ssh` command, you'll be prompted for your password. A more complicated example: to copy a file `output.txt` from a directory called `Simulation` inside your home directory at the server to the `Desktop` directory at your local machine, you would use a command like this _in the local machine_:
```
$ scp username@143.107.58.80:Simulation/output.txt ~/Desktop/
```

See [`man scp`](https://manpages.ubuntu.com/manpages/man1/scp.1.html) for more information.

## Transfer many files

O comando `scp` tem uma opção recursiva (igual à do `cp`), ou seja, que copia todo o conteúdo de uma pasta para o destino. Exemplo:

```
$ scp -r user@host:path/to/dir local_dir_copy
```

Nesse exemplo, todo o conteúdo da pasta "dir" no servidor será copiado para uma nova pasta "local_dir_copy".

Você também pode compactar os arquivos usando o `zip` ou o `tar`, transferir esse único arquivo compactado e descompactar no destino.

Daria para brincar com a capacidade de usar pipes com `tar` e `ssh`. Algo como:

```
$ tar -c file1 file2 file3 | ssh user@host tar -x --directory target_dir
```

Por fim, tem o comando `rsync`, que é muito usado para fazer backups e manter arquivos entre duas máquinas sincronizados.

# Git repositories (planned)