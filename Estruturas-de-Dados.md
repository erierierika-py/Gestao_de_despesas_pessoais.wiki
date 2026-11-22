# Estruturas de Dados

## 1. Introdução

No nosso Gestor de Despesas Pessoais utilizámos listas e dicionários em Python para organizar a informação.

Para guardar os dados, utilizámos um ficheiro JSON. Assim, quando fechamos o programa, as despesas e os rendimentos não desaparecem.

## 2. Onde ficam guardados os dados?

O principal ficheiro utilizado pela aplicação é o `data/dados.json`.

Neste ficheiro temos várias partes:

- **categorias:** lista de categorias.
- **despesas:** lista das despesas registadas.
- **rendimentos:** lista do dinheiro recebido.
- **orcamento:** guarda o limite de gastos mensal.
- **poupanca:** guarda o objetivo de poupança.
- **subscricoes:** lista dos pagamentos regulares.

As listas podem ter vários registos. Cada despesa ou rendimento é guardado como um dicionário com as respetivas informações.

## 3. Exemplo de uma despesa

Uma despesa é guardada com os seguintes dados:

```json
{
  "id": 1,
  "descricao": "Compras no supermercado",
  "valor": 25.50,
  "categoria": "Alimentação",
  "data": "22-11-2026"
}
```

O `id` permite identificar a despesa, o `valor` indica quanto foi gasto e os restantes campos ajudam a perceber em que foi gasto o dinheiro e quando.

## 4. Exemplo do ficheiro JSON

Este é um exemplo simplificado, com dados fictícios, de como a informação pode ficar organizada:

```json
{
  "categorias": [],
  "despesas": [
    {
      "id": 1,
      "descricao": "Compras no supermercado",
      "valor": 25.50,
      "categoria": "Alimentação",
      "data": "22-11-2026"
    }
  ],
  "rendimentos": [
    {
      "id": 1,
      "descricao": "Salário",
      "valor": 1000.00,
      "data": "2026-11-21",
      "tipo": "Salário"
    }
  ],
  "orcamento": {
    "limite_mensal": 500
  },
  "poupanca": {
    "objetivo": 700
  },
  "subscricoes": []
}
```

Não utilizamos uma base de dados como o MySQL. Para este projeto, o ficheiro JSON foi suficiente para guardar a informação localmente.

## 5. Como o programa lê e guarda os dados

No ficheiro `src/dados.py` temos três funções importantes:

| Função | Para que serve |
|---|---|
| `carregar()` | Lê os dados guardados no JSON. |
| `guardar(dados)` | Guarda as alterações no ficheiro. |
| `proximo_id(lista)` | Atribui o próximo ID a um novo registo. |

Por exemplo, quando adicionamos uma despesa, o programa carrega os dados existentes, acrescenta a nova despesa à lista e guarda tudo novamente no JSON.

## 6. Conclusão

A utilização de listas, dicionários e JSON ajudou-nos a organizar os dados de uma forma simples. Também facilitou a criação das funcionalidades de adicionar, consultar, editar e eliminar registos.
