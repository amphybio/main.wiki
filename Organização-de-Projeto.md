# Organização de Projetos em Computação

Este artigo-tutorial tem como objetivo descrever os conceitos e a implementação básica de um _projeto de computação científica_ como os utilizados na execução de projetos de pesquisa.

## Introdução

O termo '**projeto**' no contexto da ciência de dados ou da computação científica pode ter diferentes significados e, muitas vezes, vários significados ao mesmo tempo.  Por exemplo, ele pode se referir genericamente a um _projeto de pesquisa_ delimitado ―com começo, meio e fim― que utiliza métodos estatísticos ou computacionais; ao conjunto dos arquivos, organizados em uma estrutura de diretórios, necessário para a análise de uma determinada base de dados; ou, ainda, à aplicação do conceito abstrato de projeto por uma ferramenta que facilita a execução desse tipo de análise.

## Conceitos essenciais

Nesta seção, exploramos alguns conceitos teóricos que fundamentam a pesquisa com métodos computacionais.  Também são apresentadas recursos e aplicações comumente utilizados para a implementação de análises de dados com ferramentas de software.

Os tópicos abordados a seguir são gerais no sentido de que podem ser aplicados à maioria das linguagens de programação e programas especializados usados em ciência de dados e computação científica.  No entanto, os exemplos dos itens (4) e (5) são particulares das linguagens Python e R, muito empregadas nessas áreas.

### 1. Projeto de pesquisa

- o que define um projeto de pesquisa
- pasta com documentos e outros arquivos
- base de dados, confidencialidade e a LGPD
- sincronização de arquivos com Dropbox (multiplataforma)

### 2. Organização de arquivos

- dados (brutos, processados)
- código
- executáveis
- saída
- figuras e documentos gerados
- outros: cache, logging

### 3. Versionamento e colaboração ― repositórios de código

- sistema de controle de versão
- git: de facto standard
- sincronização de arquivos versionados
- colaboração com Git e GitHub

### 4. Unidades de software ― módulos, pacotes & cia.

- namespaces
- programação modular
- módulos em Python e pacotes em R
- "empacotando" seu projeto

### 5. Isolamento de ambiente ― _environments_ e _containers_

- reprodutibilidade computacional
- versões e configurações de software
- isolamento de ambiente de aplicação (desenvolvimento e execução)
- ambientes virtuais - Require, venv, venvr...
- virtualização e conteinerização - máquinas virtuais, Docker, podman...

### 6. Reprodutibilidade de resultados ― _workflows_ e _pipelines_

- determinismo e números aleatórios
- workflows
- automatização e pipelines
- make, snakemake, KNIME e Orange

## Tutorial: configuração de um projeto simples

- Dropbox
- git: GitHub, .git e .gitiginore
- LICENSE e README
- requirements.txt, equivalente do R
- setup
- packages: R e Python
- código fonte (src/code): módulos, bibliotecas, scripts, notebooks, etc.
- virtualenv
- snakemake

### 1. Todos os arquivos



### 2. Arquivos versionados



### 3. Pacote de software (Python e R)



### 4. Código fonte



### 5. Ambiente virtual