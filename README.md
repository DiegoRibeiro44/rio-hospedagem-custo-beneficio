# Rio Hospedagem Custo-Benefício

Análise de dados em notebook para identificar o bairro com melhor **custo-benefício** de hospedagem no Rio de Janeiro, a partir de anúncios e avaliações.

## Problema resolvido

Comparar preço e qualidade percebida dos imóveis para destacar a localização com a melhor relação entre custo e avaliação.

## Abordagem

- carregamento de dados tabulares com `pandas`;
- limpeza dos anúncios sem bairro, localização, preço ou nota, e conversão de preço para formato numérico;
- cálculo de um score simples de custo-benefício;
- agregação por bairro, com um mínimo de anúncios;
- visualização dos resultados (gráfico de barras e mapa com `folium`, limitado a uma amostra de 2.000 anúncios agrupados).

## Como o score é calculado

```text
score = (nota / nota média) / (preço / preço médio)
```

- Quanto **melhor a nota** e **menor o preço**, maior o score. Um anúncio com nota e preço iguais à média tem score 1.
- Anúncios com preço zero ou negativo são descartados.
- O score do bairro é a média dos scores dos seus anúncios. Só entram na comparação bairros com pelo menos 30 anúncios (`MIN_ANUNCIOS` no notebook), para que um bairro com poucos imóveis não vença por acaso.

Limitações: as notas costumam variar bem menos que os preços, então o preço pesa mais no resultado; e, por ser uma média, anúncios com preço muito baixo podem puxar o score do bairro para cima.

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

Use a versão detalhada (`listings.csv.gz`, descompactada): a versão resumida não traz colunas usadas no
notebook, como `review_scores_rating` e `neighbourhood_cleansed`.

Coloque o `listings.csv` em `data/raw/`. O notebook lê o caminho relativo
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

Gráfico de barras com o score médio de custo-benefício por bairro, do maior para o menor, e o nome do bairro com o melhor resultado.

## Licença

Código sob a [licença MIT](LICENSE). Dados, enunciados e outros materiais de terceiros seguem os termos de origem.
