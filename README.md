# Boston Housing Regression Analysis

Análise exploratória e regressão sobre a base **Boston Housing**, com foco em correlações e comparação entre modelos baseados em distância (k-NN) e regressão linear.

## Problema resolvido

Entender a relação entre atributos socioeconômicos e o valor-alvo dos imóveis, além de comparar estratégias de modelagem.

## Abordagem

- leitura do dataset em Excel;
- cálculo de correlação de Pearson;
- divisão treino/teste;
- avaliação de k-NN com e sem escala;
- regressão linear com e sem normalização.

## Stack

- Python 3.10+
- pandas, numpy, scipy, scikit-learn

## Estrutura

```text
boston-housing-regression-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── raw/
│       └── boston_housing.xlsx    # base incluída (versionada)
├── outputs/
└── src/
    └── boston_housing_regression_analysis.py
```

## Dados

A base (`data/raw/boston_housing.xlsx`) acompanha o projeto e é versionada — não é preciso baixar nada. O caminho é resolvido de forma relativa via `Path(__file__)`.

## Como executar

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/macOS
pip install -r requirements.txt
python src/boston_housing_regression_analysis.py
```

## Resultado esperado

O script imprime as correlações por atributo e as tabelas de erro RMSE para diferentes valores de `k` e para a regressão linear.
