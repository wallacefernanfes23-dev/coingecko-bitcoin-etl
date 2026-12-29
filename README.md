# CoinGecko Bitcoin ETL

Projeto desenvolvido em Python para praticar conceitos de ETL (Extract, Transform, Load).

O programa consulta a API da CoinGecko para obter a cotação atual do Bitcoin em dólar (USD), organiza os dados em uma tabela utilizando Pandas e salva o resultado em um arquivo CSV para histórico.

## Como funciona

1. **Extração:** requisição à API pública da CoinGecko (`/simple/price`) com a biblioteca `requests`, com tratamento de erros de conexão e de formato da resposta.
2. **Transformação:** seleção do preço em USD, registro da data e hora da coleta e organização dos dados em um DataFrame do Pandas.
3. **Carregamento:** gravação incremental no arquivo `precos_cripto.csv`, acrescentando uma nova linha a cada execução, sem apagar o histórico anterior.

## Tecnologias

- Python
- Requests
- Pandas
- API pública da CoinGecko

## Como executar

1. Instale as dependências:

```bash
pip install requests pandas
```

2. Abra o notebook `coingecko-bitcoin-etl.ipynb` (Jupyter, VS Code ou similar) e execute a célula.
3. Confira o resultado no terminal e no arquivo `precos_cripto.csv`, gerado na mesma pasta.
