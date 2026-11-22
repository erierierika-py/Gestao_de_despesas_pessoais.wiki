# Estrutura de Pastas

## 1. Introdução

Para organizar o nosso projeto, dividimos o código por pastas e ficheiros. Desta forma, não fica tudo no `main.py` e é mais fácil encontrar e alterar cada parte do programa.

## 2. Organização do projeto

A estrutura principal do Gestor de Despesas Pessoais é a seguinte:

```text
Gestao_de_despesas_pessoais/
├── main.py
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── dados.json
├── docs/                 
│   ├── conf.py           
│   ├── index.rst         
│   └── _build/html/      
├── src/
│   ├── dados.py
│   ├── despesas.py
│   ├── rendimentos.py
│   ├── saldo.py
│   ├── poupanca.py
│   ├── pesquisa.py
│   ├── subscricoes.py
│   ├── ajuda.py
│   ├── backup.py
│   ├── utilitarios.py
│   ├── categorias.py
│   ├── orcamento.py
│   └── exportar.py
├── tests/
└── backups/
```

Esta é uma versão simplificada da estrutura do projeto. A pasta `tests` contém vários ficheiros de testes, e existem também outros ficheiros de apoio, como o `__init__.py`.

## 3. Principais ficheiros

| Ficheiro | Função |
|---|---|
| `main.py` | Inicia a aplicação e apresenta o menu principal. |
| `src/despesas.py` | Permite adicionar, consultar, editar e eliminar despesas. |
| `src/rendimentos.py` | Trata do registo e da gestão dos rendimentos. |
| `src/saldo.py` | Calcula o saldo, o histórico mensal e o limite de gastos. |
| `src/poupanca.py` | Permite acompanhar o objetivo de poupança. |
| `src/dados.py` | Lê e guarda a informação no ficheiro JSON. |
| `src/utilitarios.py` | Contém funções de apoio usadas noutras partes do programa. |

Também temos ficheiros para pesquisa, subscrições, ajuda e backups. Na versão do projeto que analisámos, alguns destes módulos ainda não estavam disponíveis através do menu principal. Os ficheiros `categorias.py`, `orcamento.py` e `exportar.py` ainda não tinham funcionalidades desenvolvidas nessa versão.

## 4. Outras pastas e ficheiros

- **`data/`** — Guarda os ficheiros JSON. O principal ficheiro utilizado pela aplicação é o `dados.json`.
- **`tests/`** — Contém os testes que ajudam a verificar se algumas funções estão a trabalhar corretamente.
- **`backups/`** — Pasta destinada a cópias de segurança dos dados.
- **`README.md`** — Apresenta as informações gerais do projeto.
- **`requirements.txt`** — Ficheiro usado para indicar dependências; na versão analisada estava vazio.
- **`.gitignore`** — Indica ao Git quais os ficheiros que não devem ser incluídos no controlo de versões.

## 5. Conclusão

Esta organização ajudou-nos a dividir o trabalho entre os elementos do grupo. Como cada funcionalidade está num ficheiro diferente, tornou-se mais fácil trabalhar no código, encontrar erros e juntar as alterações no GitHub.
