## How to use the server as a git remote repository

### 1. Getting access permission

For you to gain access to the [git](/amphybio/main/wiki/git) repositories in the server, it's necessary to add your public cryptographic key (ex.: RSA public key) to the list of authorized keys in the server.  If you don't know how to use public-private authentication, check [this article](https://serverpilot.io/docs/how-to-use-ssh-public-key-authentication/) first.

The list of authorized keys for git is constructed from the users' lists of authorized keys. Therefore, you just need to add your public key —for example, the file named `id_rsa.pub` inside the `~/.ssh/` directory of your personal computer— to your user's `~/.ssh/authorized_keys` file on the EACH server. It can be achieved with this command:

    $ ssh-copy-id user@143.107.58.80

> **Note:** Any time `user` appears in a command, it must be substituted by your username _on the server_.

**Wait for about a minute** for the server to update the list of authorized keys for git, then try to clone the repository `main` to your machine:

    $ git clone git@143.107.58.80:main

### 2. List repositories on the server

    $ ssh user@143.107.58.80 ls -d '~git/*.git'

### 3. Create a new (empty) repository on the server

    $ ssh git@143.107.58.80 git-init repo-name

### 4a. Populate the server repository, setting it as the upstream tracking remote
(Inside the local repository directory.)

    $ git remote add origin git@143.107.58.80:repo-name
    $ git push --set-upstream origin

### 4b. Populate the server repository, setting it as a secondary remote

    $ git remote add each git@143.107.58.80:repo-name
    $ git push each

### 5. Clone an existing repository from the server

    $ git clone git@143.107.58.80:repo-name