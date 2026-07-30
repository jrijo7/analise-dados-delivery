# 🍔 Análise de Dados - Delivery App

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Contexto do Projeto
Este projeto foi desenvolvido como parte de um desafio prático de Análise de Dados. O objetivo principal é extrair insights estratégicos a partir do histórico de pedidos de um aplicativo de delivery, auxiliando na tomada de decisão do negócio.

A análise engloba todo o ciclo de manipulação de dados: desde o tratamento de valores inconsistentes até o cálculo de KPIs de vendas.

## 🛠️ Etapas e Metodologia
O projeto foi estruturado nas seguintes etapas:
1. **Análise Exploratória de Dados (EDA):** Entendimento inicial da estrutura, tipos de dados e volumetria.
2. **Tratamento de Dados:** Identificação e preenchimento de valores ausentes (NaN) e remoção de registros inválidos para garantir a consistência das métricas.
3. **Feature Engineering:** Criação de novas variáveis, como a Receita por Item, cruzando dados de quantidade e preço unitário.
4. **Integração de Dados (Merge):** Cruzamento da base de transações (`pedidos.csv`) com o banco de produtos (`cardapio.csv`) utilizando junções à esquerda (*Left Join*).
5. **Análise Temporal e Agregações:** Agrupamento de dados para identificar os itens mais vendidos, faturamento por categoria e sazonalidade mensal.
6. **Cálculo de KPIs:** Extração de indicadores-chave, como Receita Total, Volume de Itens Vendidos e Ticket Médio.

## 📁 Estrutura do Repositório

```text
├── dados/
│   ├── pedidos.csv       # Histórico de transações dos clientes
│   └── cardapio.csv      # Base de produtos e categorias
├── analise_delivery.ipynb # Notebook com o código e análises
└── README.md             # Documentação do projeto
