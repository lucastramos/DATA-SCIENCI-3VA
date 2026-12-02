# Airbnb, renda e densidade nos bairros do Rio de Janeiro

Projeto da 3ª VA de Data Science. Integra o dataset do trabalho de limpeza (anúncios do Airbnb no Rio) com dados do Censo 2022 do IBGE por bairro.

## Tema e pergunta-guia

**Tema:** oferta e preço de hospedagem por Airbnb nos bairros do Rio de Janeiro.

**Pergunta-guia:** os bairros do Rio de Janeiro com maior renda e menor densidade de moradores concentram mais anúncios e diárias mais caras no Airbnb?

## Integrantes

| Nome | GitHub |
|---|---|
| Lucas Ramos | @lucastramos |
| Gabriel Henrique Ventura Pinto | @Gabrielhvp |

## Fontes de dados

| # | Fonte | Publicador | Link | Data da coleta | Formato | Papel |
|---|---|---|---|---|---|---|
| 1 | Inside Airbnb — Rio de Janeiro, `listings.csv.gz` | Inside Airbnb | https://insideairbnb.com/get-the-data/ | Raspagem de 23 a 29/09/2026; download em 02/12/2026 | CSV compactado (gzip) | **Fonte principal** (trabalho de limpeza) |
| 2 | Censo Demográfico 2022 — Agregados por bairros, **Básico** (população, domicílios, área) | IBGE | https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Agregados_por_Setores_Censitarios/Agregados_por_Bairro_csv/ | 02/12/2026 (arquivo de 20/05/2026) | CSV compactado (zip), `;`, latin-1 | **Fonte nova 1** |
| 3 | Censo Demográfico 2022 — Agregados por bairros, **Rendimento do responsável** | IBGE | https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Agregados_por_Setores_Censitarios_Rendimento_do_Responsavel/ | 02/12/2026 (arquivo de 08/05/2026) | CSV compactado (zip), `;`, latin-1 | **Fonte nova 2** |

As fontes novas são de um publicador (IBGE) diferente do da fonte principal (Inside Airbnb). Os dicionários de dados do IBGE estão em `dados/brutos/` (`dicionario_agregados.xlsx` e `dicionario_renda_responsavel.xlsx`).

## Estrutura do repositório

```
├── README.md
├── requirements.txt
├── dados/
│   ├── brutos/          # arquivos originais, sem alteração
│   └── processados/     # saídas geradas pelos notebooks
├── notebooks/
│   └── 01_extracao_integracao.ipynb
└── figuras/
```

## Como rodar

```
pip install -r requirements.txt
jupyter notebook notebooks/01_extracao_integracao.ipynb
```

Depois, no Jupyter: **Kernel → Restart & Run All**. O notebook lê de `dados/brutos/` e grava em `dados/processados/`.

## Status — CP1 (Semana 16)

- [x] Leitura da fonte principal e das 2 fontes novas
- [x] Limpeza básica das fontes novas: tipos, vírgula decimal, textos, ausentes, duplicidades
- [x] Harmonização da chave de bairro: sem acento, minúsculas, de-para de grafias
- [x] Merge IBGE × IBGE (`one_to_one`) e Airbnb × IBGE (`many_to_one` e `one_to_one`), com `indicator=True` e `validate=`
- [x] Linhas antes e depois e registros sem correspondência explicados no notebook

**Resumo da integração:** 39.933 anúncios limpos, todos casados com um bairro do IBGE (nenhuma linha multiplicada). Dos 162 bairros oficiais, 156 têm anúncio. Os outros 6 (Costa Barros, Deodoro, Gericinó, Jacarezinho, Lapa e Vila Kennedy) não aparecem no Airbnb, e o motivo está explicado no notebook.
