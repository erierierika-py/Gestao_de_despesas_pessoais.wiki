# Instalação e Execução

## 1. Introdução

Nesta página vamos explicar como instalar e executar o nosso Gestor de Despesas Pessoais.

A aplicação foi desenvolvida em Python e funciona através do terminal.

## 2. Programas necessários

Para utilizar e trabalhar no projeto, usamos os seguintes programas:

- **Python** — Para executar a aplicação.
- **Visual Studio Code** — Para escrever e editar o código.
- **Git e Git Bash** — Para descarregar e atualizar o projeto.
- **GitHub** — Para guardar e partilhar o código entre os elementos do grupo.

## 3. Descarregar o projeto

Para descarregar o projeto, abrimos o Git Bash e escrevemos:

```bash
git clone https://github.com/erierierika-py/Gestao_de_despesas_pessoais.git
```

Depois entramos na pasta do projeto:

```bash
cd Gestao_de_despesas_pessoais
```

## 4. Atualizar o projeto

Como trabalhamos em grupo, utilizamos a branch `develop` para juntar as funcionalidades.

Para atualizar o projeto, usamos:

```bash
git status
git switch develop
git pull origin develop
```

Antes de mudar de branch, devemos confirmar que não temos alterações por guardar.

## 5. Executar a aplicação

Para abrir o projeto no Visual Studio Code, escrevemos:

```bash
code .
```

Depois, no terminal, executamos:

```bash
python main.py
```

O programa inicia e, depois do login, apresenta um menu onde podemos escolher as diferentes funcionalidades.

## 6. Armazenamento dos dados

As informações são guardadas no ficheiro `data/dados.json`.

Este ficheiro permite guardar as despesas, os rendimentos e outros dados, mesmo depois de fecharmos o programa.

## 7. Conclusão

A aplicação é simples de instalar e utilizar, sendo necessário principalmente ter o Python instalado.

O GitHub permite que todos os elementos do grupo partilhem o código e acompanhem as alterações realizadas durante o desenvolvimento.