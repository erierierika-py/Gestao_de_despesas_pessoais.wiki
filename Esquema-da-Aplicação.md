# Esquema da Aplicação

## 1. Introdução

Nesta página mostramos um esquema simples do nosso Gestor de Despesas Pessoais, para ser mais fácil perceber como o programa está organizado.

A aplicação foi feita em Python e funciona através do terminal. O utilizador escolhe uma opção do menu principal e o programa abre a funcionalidade correspondente.

## 2. Esquema dos menus

```text
GESTOR DE DESPESAS PESSOAIS (main.py)
|
|-- 1 - Adicionar despesa
|-- 2 - Consultar despesas
|-- 3 - Editar despesa
|-- 4 - Remover despesa
|
|-- 5 - Rendimentos
|   |-- 1 - Registar rendimento
|   |-- 2 - Listar rendimentos
|   |-- 3 - Alterar rendimento
|   |-- 4 - Eliminar rendimento
|   `-- 0 - Voltar
|
|-- 6 - Saldo e historico
|   |-- 1 - Saldo total
|   |-- 2 - Resumo de um mes
|   |-- 3 - Historico mes a mes
|   |-- 4 - Definir limite de gastos mensal
|   |-- 5 - Consultar limite restante
|   `-- 0 - Voltar
|
|-- 7 - Poupanca
|   |-- 1 - Ver progresso
|   |-- 2 - Definir/alterar objetivo
|   `-- 0 - Voltar
|
`-- 0 - Sair
```

**Nota:** na versão do `main.py` que analisámos, as opções 6 e 7 aparecem sem descrição no menu principal, mas já abrem os menus de saldo e de poupança. No esquema acima colocámos os nomes dessas funcionalidades para ser mais fácil compreender a sua organização.

## 3. Como funciona uma opção

Por exemplo, quando escolhemos a opção **1 - Adicionar despesa**, acontece o seguinte:

1. O programa pede a descrição, o valor, a categoria e a data da despesa.
2. O ficheiro `src/despesas.py` trata dessa informação.
3. O programa lê os dados que já existem e acrescenta a nova despesa.
4. A informação é guardada no ficheiro `data/dados.json`.
5. No final, aparece uma mensagem a confirmar o registo e é apresentado o valor restante do limite mensal, caso esteja definido.

Podemos representar esse processo assim:

```text
Utilizador
    |
    v
Menu principal (main.py)
    |
    v
Adicionar despesa (src/despesas.py)
    |
    v
Ler e guardar dados (src/dados.py)
    |
    v
Ficheiro data/dados.json
```

## 4. Organização do programa

Dividimos a aplicação em vários ficheiros para facilitar o desenvolvimento em grupo:

- **`main.py`** apresenta o menu principal.
- **`src/despesas.py`** trata das operações com despesas.
- **`src/rendimentos.py`** trata das operações com rendimentos.
- **`src/saldo.py`** calcula o saldo, o histórico e o limite de gastos.
- **`src/poupanca.py`** permite definir e consultar o objetivo de poupança.
- **`src/dados.py`** é responsável por ler e guardar os dados em JSON.

## 5. Conclusão

Este esquema ajuda-nos a perceber como as diferentes partes do programa estão ligadas. Também torna mais fácil encontrar o ficheiro que precisamos de alterar quando queremos corrigir um erro ou adicionar uma funcionalidade.
