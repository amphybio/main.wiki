_Read this article in English: [[Server access]]_

---

**Conteúdo**

- [Criação de Conta](#criação-de-conta)
- [Acesso com SSH](#acesso-com-ssh)
  - [Gerando seu par de chaves](#gerando-seu-par-de-chaves)
  - [Registrando sua primeira chave pública nos servidores](#registrandos-sua-primeira-chave-pública-nos-servidores)
  - [Acessando os servidores](#acessando-os-servidores)
- [Recursos](#recursos)

---

O Laboratório AMPhyBio possui dois servidores dedicados, chamados de _[eve](https://flybase.org/reports/FBgn0000606.html)_ e _[antp](https://flybase.org/reports/FBgn0260642.html)_, que estão localizados fisicamente na EACH-USP e são acessíveis via Internet por seu **endereço IP público** compartilhado: **`143.107.58.80`**. Eles podem ser utilizados para trabalho remoto ou para executar tarefas computacionalmente intensivas.

O principal método de acesso é por uma conexão de terminal com **Secure Shell (SSH)**. Aplicações gráficas podem ser executadas com o SSH usando _X forwarding_. Outras formas de acesso aos recursos dos servidores (exemplo: interface web do RStudio Server ou JupyterLab) podem ser configuradas no futuro de acordo com a necessidade.

# Criação de conta

1. Peça para algum membro do "time" [sysadmin](https://github.com/orgs/amphybio/teams/sysadmin/members) criar uma conta de usuário para você;
1. Se sua conta for criada com uma senha aleatória, altere sua senha quando fizer login pela primeira vez (_em ambos os servidores_) usando o seguinte comando:
```
$ passwd
```

# Acesso com SSH

As versões mais recentes dos principais sistemas operacionais vêm com um _cliente OpenSSH_ pré-instalado por padrão —incluindo o Windows, no qual ele só precisa [ser ativado](https://winaero.com/blog/enable-openssh-client-windows-10/).

Para conectar-se a qualquer um dos dois servidores, você precisará criar e registrar **suas credenciais criptográficas**. O _servidor SSH_ do _eve_ e do _antp_ está configurado para autenticar usuários usando pares de chaves criptográficas público-privadas.

## Gerando seu par de chaves
Para gerar um par de chaves público-privada do tipo RSA de 4096 bits, siga este passo-a-passo:
1. Abra um terminal ou prompt de comando (Windows);
1. Execute o comando abaixo:
    ```
    $ ssh-keygen -b 4096
    ```
1. Serão solicitados um nome¹ para os arquivos contendo as chaves criadas e a pasta onde eles serão armazenados —selecione a opção padrão pressionando `Enter`;
1. A seguir, escolha uma **senha forte** para proteger a sua chave privada;
1. Se tudo estiver correto, será exibido um _fingerprint_ da chave pública gerada.

> ¹ O arquivo da chave privada não tem extensão no nome, já o da chave pública receberá a extensão `.pub`.

## Registrando sua primeira chave pública nos servidores
Envie o arquivo contendo sua chave _pública_ (localização padrão: `/home/username/.ssh/id_rsa.pub`) ou copie seu conteúdo por e-mail para um sysadmin solicitando seu registro. Após a primeira chave ser configurada, você poderá registrar chaves extras por conta própria. 

## Acessando os servidores
O servidor _eve_ é acessado pelo endereço IP `143.107.58.80` usando a porta padrão do SSH (porta `22`). O servidor _antp_ é acessado pelo o mesmo endereço, mas usando uma porta alternativa: **`2222`**.

**Para conectar-se ao _eve_**, abra uma janela de terminal e use o comando `ssh` com o _seu nome de usuário no servidor_ e o endereço IP conforme o exemplo:
```
$ ssh username@143.107.58.80
```

**Para conectar-se ao _antp_**, é necessário passar o número da porta `2222` como opção para o comando `ssh`:
```
$ ssh -p 2222 username@143.107.58.80
```

# Recursos

Para aprender mais sobre o comando `ssh`, este tutorial será útil: https://www.ssh.com/academy/ssh/command.