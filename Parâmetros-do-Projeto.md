# Parâmetros do Projeto

## 1. Introdução

Nesta página vamos apresentar algumas configurações e regras importantes do nosso Gestor de Despesas Pessoais.

O programa foi desenvolvido em Python e funciona através do terminal. Os valores introduzidos pelo utilizador são guardados num ficheiro JSON.

## 2. Informações gerais

| Parâmetro | Informação |
|---|---|
| Linguagem | Python 3 |
| Tipo de aplicação | Programa de consola |
| Ficheiro principal | `main.py` |
| Ficheiro de dados | `data/dados.json` |
| Moeda utilizada | Euro (€) |
| Armazenamento | Ficheiro JSON local |

Para executar o programa, utilizamos o comando `python main.py` na pasta principal do projeto.

## 3. Limite de gastos mensal

Uma das funcionalidades permite ao utilizador definir quanto pretende gastar por mês.

- O limite mensal começa com o valor `0`, ou seja, ainda não foi definido.
- Para definir um limite, é necessário introduzir um valor maior que zero.
- Quando os gastos chegam aos **80% do limite**, o programa mostra um aviso.
- Se o limite for atingido ou ultrapassado, aparece outro aviso.

Por exemplo, se definirmos um limite de **500 €** e gastarmos **400 €**, o programa avisa que estamos perto do limite.

O programa não impede o registo de novas despesas. Apenas informa o utilizador sobre os gastos.

## 4. Objetivo de poupança

Também podemos definir um objetivo de poupança.

Inicialmente, o objetivo tem o valor `0`. Para o alterar, o utilizador deve introduzir um valor maior que zero.

O programa calcula o valor poupado através da diferença entre os rendimentos e as despesas e mostra o progresso em relação ao objetivo escolhido.

## 5. Regras para introduzir os dados

Para evitar alguns erros, existem regras no preenchimento dos registos:

- **Despesas:** a descrição e a categoria não podem estar vazias, e o valor tem de ser maior que zero.
- **Data das despesas:** é pedido o formato `DD-MM-AAAA`, mas, na versão analisada, a data ainda não é validada.
- **Rendimentos:** o valor tem de ser maior que zero, a data usa o formato `AAAA-MM-DD` e o tipo pode ser `Salário` ou `Outro`.
- **Consulta mensal:** para escolher um mês, utilizamos o formato `AAAA-MM`, por exemplo `2026-11`.
- **ID:** cada nova despesa ou rendimento recebe um número para ser mais fácil identificar o registo.

## 6. Conclusão

Estas configurações ajudam o programa a organizar os dados e a fazer os cálculos do saldo, do limite mensal e da poupança.

O utilizador pode alterar o limite de gastos e o objetivo de poupança através dos menus, sem precisar de modificar o código.
