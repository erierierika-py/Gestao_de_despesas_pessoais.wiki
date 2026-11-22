# Git e Colaboração

## 1. Introdução

Para desenvolver o nosso projeto em grupo, utilizámos o Git e o GitHub. Estas ferramentas ajudaram-nos a trabalhar em diferentes partes do programa, guardar alterações e juntar o trabalho de cada elemento.

## 2. Organização das branches

No nosso projeto utilizámos três tipos de branches:

- **main:** branch principal do projeto.
- **develop:** branch onde juntamos e testamos as funcionalidades.
- **feature:** branches criadas para desenvolver cada tarefa em separado.

Alguns exemplos de branches utilizadas foram:

- `feature/issue-1-adicionar-despesas`
- `feature/issue-2-consultar-despesas`
- `feature/issue-3-editar-despesas`
- `feature/issue-4-eliminar-despesas`

Depois de terminar uma funcionalidade, criámos um Pull Request para juntar as alterações à `develop`.

## 3. Como trabalhamos em equipa

Para organizar o desenvolvimento, seguimos estes passos:

1. Criar um Issue com a tarefa a realizar.
2. Criar uma branch para essa tarefa.
3. Fazer as alterações ao código.
4. Testar a funcionalidade.
5. Fazer commit e push.
6. Criar um Pull Request para a `develop`.

Desta forma, foi mais fácil acompanhar o trabalho e evitar alterações diretas na branch principal.

## 4. Comandos Git mais utilizados

| Comando | Para que serve |
|---|---|
| `git status` | Verificar o estado dos ficheiros. |
| `git switch develop` | Mudar para a branch `develop`. |
| `git pull origin develop` | Atualizar a `develop` com o código remoto. |
| `git switch -c feature/nome` | Criar uma branch nova. |
| `git add nome_do_ficheiro` | Preparar um ficheiro para o commit. |
| `git commit -m "mensagem"` | Guardar as alterações no histórico. |
| `git push` | Enviar os commits para o GitHub. |
| `git branch` | Ver as branches locais. |

Antes de mudar de branch, verificamos se existem alterações por guardar. Também tentamos fazer commits com mensagens claras.

## 5. Pull Requests e merges

Os Pull Requests permitem rever e juntar alterações de uma branch a outra.

Durante o projeto, também tivemos alguns conflitos de merge, quando diferentes alterações afetavam as mesmas partes do código. Para os resolver, comparámos as versões, corrigimos o código e verificámos se o programa continuava a funcionar.

## 6. Conclusão

O Git e o GitHub foram importantes para organizar o trabalho em grupo. Com estas ferramentas aprendemos a utilizar branches, commits e Pull Requests e conseguimos desenvolver o projeto de forma mais organizada.
