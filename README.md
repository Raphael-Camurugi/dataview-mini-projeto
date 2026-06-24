# DataView — Análise Exploratória de Dados de Vendas

Projeto avaliativo do curso **SCTEC — Desenvolvedor(a) em IA para Análise Preditiva, Módulo 1**.

Realiza uma EDA (Exploratory Data Analysis) completa sobre um dataset real de vendas de varejo,
cobrindo carga de dados, limpeza, tratamento de outliers, engenharia de features, agregações,
segmentação de clientes, estatísticas com NumPy e visualizações.

---

## Dataset

**Fonte:** [Dirty Retail Store Sales — Kaggle](https://www.kaggle.com/datasets/)  
**Arquivo:** `data/raw/retail_store_sales.csv`  
**Tamanho original:** 12.575 transações × 11 colunas

Colunas originais mapeadas para:

| Original | Renomeada |
|---|---|
| Transaction ID | id_venda |
| Customer ID | cliente |
| Category | categoria |
| Item | produto |
| Price Per Unit | preco_unitario |
| Quantity | quantidade |
| Total Spent | total_gasto_original |
| Payment Method | metodo_pagamento |
| Location | canal_venda |
| Transaction Date | data_venda |
| Discount Applied | desconto_aplicado |

> **Coluna `regiao` — SIMULADA (não veio do Kaggle)**
>
> O dataset original (Dirty Retail Store Sales) **não possui nenhuma informação geográfica**.
> A coluna `regiao` (valores: Centro-Oeste, Nordeste, Norte, Sudeste, Sul) foi criada
> artificialmente no notebook com `numpy.random.default_rng(seed=42)` exclusivamente para
> fins didáticos.
>
> **Método de geração:** o sorteio é feito **por cliente único** (não por linha). Cada
> `Customer ID` recebe uma região e mantém essa região em todas as suas transações ao longo
> do dataset — simulando que o cliente reside em um endereço fixo. A seed fixa garante que
> o resultado seja idêntico a cada execução do notebook.
>
> **Implicação:** qualquer diferença observada entre regiões nos gráficos e tabelas é
> produto do acaso do sorteio, não de um padrão real de vendas. **Não use a coluna
> `regiao` para conclusões de negócio.**

---

## Como Rodar

### Pré-requisitos

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Executar o notebook

```bash
cd notebooks
jupyter notebook dataview.ipynb
```

Ou para executar em lote e salvar os outputs:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/dataview.ipynb
```

---

## Estrutura de Pastas

```
Mini Projeto/
├── data/
│   ├── raw/
│   │   └── retail_store_sales.csv          # dataset bruto (entrada)
│   ├── processed/
│   │   ├── v1_com_outliers/
│   │   │   └── vendas_v1.csv               # limpo, outliers mantidos
│   │   └── v2_outliers_tratado/
│   │       └── vendas_v2.csv               # limpo, outliers removidos (IQR)
│   └── final/
│       └── vendas_final.csv                # dataset final com todas as features
│
├── notebooks/
│   └── dataview.ipynb                      # notebook principal
│
├── outputs/
│   ├── graficos/
│   │   ├── receita_por_mes.png             # gráfico de linha
│   │   ├── top_produtos.png                # gráfico de barras
│   │   ├── boxplot_canal.png               # boxplot por canal de venda
│   │   └── dist_regiao.png                 # boxplot por região (SIMULADA)
│   ├── receita_por_mes.csv
│   ├── top5_produtos.csv
│   ├── receita_categoria.csv
│   ├── receita_canal.csv
│   ├── receita_regiao.csv                  # baseado em coluna SIMULADA
│   ├── segmentos_clientes.csv
│   └── estatisticas_gerais.json
│
└── README.md
```

---

## Requisitos Implementados

| RF | Descrição |
|---|---|
| RF01 | Carga do CSV real, renomeação de colunas, criação da coluna `regiao` **simulada por cliente** (seed fixa, não veio do Kaggle) |
| RF02 | Inspeção: shape, dtypes, nulos, describe, preview |
| RF03 | Limpeza com `re`, `pd.to_datetime`, remoção de nulos em colunas obrigatórias → `vendas_v1.csv` |
| RF04 | Detecção e remoção de outliers com IQR via `tratar_outliers()` reutilizável → `vendas_v2.csv` |
| RF05 | Features derivadas: `receita_total`, `mes`, `trimestre`, `ano`, `faixa_receita_item` (`np.select`) |
| RF06 | Agregações com `groupby`: por mês, top produtos, categoria, canal e região |
| RF07 | Segmentação de clientes Bronze/Prata/Ouro via `groupby + apply + lambda` |
| RF08 | Estatísticas NumPy puro: `mean`, `median`, `std`, `percentile`, broadcasting, boolean indexing |
| RF09 | 4 gráficos salvos em `outputs/graficos/`: linha (mês), barras (top produtos), boxplot (canal), boxplot (região simulada) |
| RF10 | Pipeline de ordem superior `aplicar_pipeline()` que recebe lista de funções como argumento |
| RF11 | Exportação de métricas em CSV e JSON; leitura do JSON com `json.load()` para confirmar gravação |
| RF12 | Dataset final em `data/final/vendas_final.csv`; checklist de arquivos gerados |

---

## Resultados Resumidos

- **Linhas após limpeza (v1):** 11.362 (removidas 1.213 com produto/preço/quantidade nulos)
- **Linhas após remoção de outliers (v2):** 11.306
- **Receita total:** R$ 1.450.038,50
- **Receita média por transação:** R$ 128,25
- **Período dos dados:** 01/01/2022 a 18/01/2025
