# Rio Hospedagem Custo-Benefício

Análise de dados em notebook para identificar o bairro com melhor **custo-benefício** de hospedagem no Rio de Janeiro, a partir de anúncios e avaliações.

## Problema resolvido

Comparar preço e qualidade percebida dos imóveis para destacar a localização com a melhor relação entre custo e avaliação.

## Abordagem

- carregamento de dados tabulares com `pandas`;
- limpeza de valores nulos e conversão de preço para formato numérico;
- cálculo de um score simples de custo-benefício;
- agregação por bairro;
- visualização dos resultados (gráfico de barras e mapa com `folium`).

## Stack

- Python 3.10+
- Jupyter Notebook
- pandas
- matplotlib
- folium

## Estrutura

```text
rio-hospedagem-custo-beneficio/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── analise-rio-hospedagem.ipynb
├── data/
│   ├── raw/         # listings.csv (não versionado)
│   └── processed/
├── outputs/
└── src/             # reservado para scripts auxiliares
```

## Dados

Usa o arquivo `listings.csv` do projeto **Inside Airbnb** (cidade: Rio de Janeiro):
<http://insideairbnb.com/get-the-data/>

Baixe o `listings.csv` e coloque-o em `data/raw/`. O notebook lê o caminho relativo
`../data/raw/listings.csv` (a partir da pasta `notebooks/`). O arquivo não é versionado
(ver `.gitignore`).

## Como executar

```bash
# 1. ambiente virtual
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/macOS

# 2. dependências
pip install -r requirements.txt

# 3. coloque data/raw/listings.csv (ver seção Dados)

# 4. abra o notebook
jupyter notebook notebooks/analise-rio-hospedagem.ipynb
```

Execute as células em ordem. Como o notebook usa `../data/raw/listings.csv`, o kernel
deve estar na pasta `notebooks/` (comportamento padrão ao abrir o notebook por ali).

## Resultado esperado

Gráfico de barras com o score médio de custo-benefício por bairro e a identificação do bairro com o melhor resultado.
