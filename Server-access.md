_Leia este artigo em português: [[Acesso aos servidores]]_

--- 

The AMPhyBio Laboratoy has two dedicated servers, named _[eve](https://flybase.org/reports/FBgn0000606.html)_ and _[antp](https://flybase.org/reports/FBgn0260642.html)_, which are physically located at EACH-USP and accessible through the Internet via their shared **fixed IP address: `143.107.58.80`**. They may be used for remote work and to execute computationally intensive jobs. **The main access method is via a Secure Shell (SSH)** terminal connection, but others (ex.: RStudio Server or JupyterLab using a web browser) may be set up if necessary. GUI applications can be run with X forwarding over SSH.

# Account creation
1. Ask any [sysadmin](https://github.com/orgs/amphybio/teams/sysadmin/members) team member to create an account for you;
1. If the account is created with a random password, log in for the first time and change the password with the command:
```
$ passwd
```

# SSH access
The most recent versions of all major operating systems come with the _OpenSSH client_ pre-installed by default —including Windows, in which it just needs to [be enabled](https://winaero.com/blog/enable-openssh-client-windows-10/).

For connecting to any of the servers, you'll need to create and register **your cryptographic credentials**. The _SSH server_ in both _eve_ and _antp_ is set up to authenticate users by using public-private cryptographic key pairs.

## Generating your key pair
1. Open a terminal or command prompt (Windows);
1. Run the following command to generate the RSA keys;
    ```
    $ ssh-keygen
    ```
1. You'll be prompted to insert a name for the files that will hold the created keys and the folder where they will be stored —press _Enter_ to accept the default location. The private key file has no name extension, while the public key one will receive a `.pub` extension;
1. Then, choose a **strong password** to protect your private key;
1. If everything went right, a _fingerprint_ of the generated public key will be displayed.

## Registering your first public key in the servers
Send the file holding your _public key_ (default location: `/home/username/.ssh/id_rsa.pub`) by e-mail to a sysadmin asking it to be registered. After the first key is configured, you'll be able to register extra keys by yourself.

## Accessing the servers
The _eve_ server is accessed by the IP address `143.107.58.80` using the standard SSH port (the TCP port of number `22`). The _antp_ server is accessed by the same address, but using an alternative port: **`2222`**.

**To connect to _eve_**, open a terminal window and use the `ssh` command with _your server's username_ and the IP address as follows:
```
$ ssh username@143.107.58.80
```

You'll be prompted for your private key's password. If the connection is successful, you'll see a text banner with the server's information. You're now online!

**To connect to _antp_**, it's necessary to pass the port number `2222` as an option to the `ssh` command:
```
$ ssh -p 2222 username@143.107.58.80
```

---

If you want to learn more about the `ssh` command, this tutorial may be helpful: https://www.ssh.com/academy/ssh/command.