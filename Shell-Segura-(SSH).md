_Read this article in English: [[Secure Shell (SSH)]]_

<details>
  <summary><b><u>Conteúdo</u></b></summary>

  - [Instalação de cliente SSH](#instalação-de-cliente-SSH)
    - [Debian ou Ubuntu Linux](#debian-ou-ubuntu-linux)
    - [Windows](#windows)
  - [Configuração permanente](#configuração-permanente)
  - [Autenticação com chave criptográfica (RSA)](#autenticação-com-chave-criptográfica-rsa)
  - [Programas com interface gráfica (_X forwarding_)](#programas-com-interface-gráfica-x-forwarding)
  - [Transferência de arquivos (SCP)](#transferência-de-arquivos-scp)
  - [Recursos](#recursos)

</details>

---

# Instalação de cliente SSH

Sistemas operacionais **Unix**, como GNU/Linux e macOS, costumam ter um cliente SSH instalado por padrão. No **Windows**, desde a versão 10, um cliente SSH de linha de comando também vem pré-instalado, precisando apenas ser ativado.

Para verificar se o cliente SSH está instalado no seu sistema Unix, execute o comando abaixo em um terminal. Se ele estiver instalado corretamente, a versão do programa será exibida.

    $ ssh -V

## Debian ou Ubuntu Linux

Caso o cliente SSH não esteja presente em uma distribuição Linux baseada em Debian ou Ubuntu, basta instalar o pacote `openssh-client` com o comando:

    $ sudo apt install openssh-client

## Windows

Há diversas opções de cliente SSH para Windows 10/11. Algumas delas são:
- [OpenSSH](https://learn.microsoft.com/pt-br/windows-server/administration/openssh/openssh_install_firstuse) ― cliente de _linha de comando_ pré-instalado (é necessário ativá-lo)
- [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/) ― cliente de interface gráfica clássico
- [MobaXterm](https://mobaxterm.mobatek.net/) ― cliente de interface gráfica com servidor X embutido (necessário para _X forwarding_)
 
# Configuração permanente

Para [acessar os servidores](/amphybio/main/wiki/Acesso-aos-servidores) do Laboratório AMPhyBio, as informações requeridas para conexão podem ser inseridas manualmente a cada sessão ou armazenadas em uma configuração permanente do cliente SSH.

Por exemplo, para se conectar ao servidor _antp_ usando o cliente OpenSSH (em qualquer sistema operacional), usa-se um comando no formato:

    $ ssh -p 2222 <username>@143.107.158.80

em que `<username>` deve ser substituído pelo seu nome de usuário **no _antp_** e `2222` é o número da porta TCP para acesso a esse servidor, que precisa ser especificada pois é diferente da porta padrão usada para o servidor _eve_ (22).

Essas informações podem ser armazenadas em um arquivo de configuração para simplificar o comando de conexão ao _antp_. A seguir, está um exemplo de arquivo de configuração do cliente OpenSSH que tem formato de texto simples e, por padrão, fica localizado em `$HOME/.ssh/config`. Esta configuração seria para a conta de um usuário hipotético chamado "`fulano`":

```
Host antp
    HostName 143.107.58.80
    Port 2222
    User fulano
```

Com este arquivo salvo com o nome e no lugar corretos, o comando para conexão com o servidor _antp_ passa a ser apenas:

    $ ssh antp

Um exemplo mais completo de arquivo de configuração para acessar os servidores do Laboratório AMPhyBio pode ser obtido [aqui](https://github.com/amphybio/main/blob/master/example/ssh_config).

**Nota para usuários Windows:** configurações semelhantes podem ser definidas para clientes SSH com interface gráfica do Windows como o PuTTY e o MobaXterm.

# Autenticação com chave criptográfica (RSA)

Ver: https://github.com/amphybio/main/wiki/Acesso-aos-servidores#gerando-seu-par-de-chaves

# Programas com interface gráfica (_X forwarding_)

Graças ao protocolo X Window System (também conhecido como X11), é possível executar programas com interface gráfica nos servidores e exibir a sua(s) janela(s) no computador cliente através de uma conexão SSH. Por exemplo, para executar a interface gráfica do programa Maple no servidor _eve_, o comando abaixo seria suficiente:

    $ ssh -CY <username>@143.107.58.80 xmaple

As opções `-C` e `-Y` do comando `ssh` ativam, respectivamente, a compressão de dados e a função _X forwarding_ "confiável" para esta conexão.

Se desejar apenas verificar o _X forwarding_ em uma conexão SSH, há um programa de demonstração iniciado pelo comando `xeyes` que serve para testar se a exibição de janela e a captura do mouse estão funcionando.

# Transferência de arquivos (SCP)

_TODO_

# Recursos

Tutorial básico para o cliente SSH de linha de comando: [[https://www.ssh.com/ssh/command]]
Para aprender mais sobre o comando `ssh`, este tutorial será útil: https://www.ssh.com/academy/ssh/command.