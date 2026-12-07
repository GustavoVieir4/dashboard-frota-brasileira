# Evolução da Frota Brasileira (2021–2025)

## Sobre o projeto

Projeto de **análise de dados e Business Intelligence** sobre a evolução da frota de veículos registrada no Brasil entre **dezembro de 2021 e dezembro de 2025**, com dados públicos da **Secretaria Nacional de Trânsito (Senatran)**.

Os cinco arquivos anuais de **Frota por Município e Tipo** foram importados no Power BI e preparados no Power Query, com verificações de valores nulos, duplicidades e tipos de dados, consolidação das bases e criação dos relacionamentos.

## Dashboard

[**Abrir relatório no Power BI**](https://app.powerbi.com/groups/me/reports/d24ef774-0635-4c49-8bdd-d7179c29a76c)

Publicado em **7 de dezembro de 2026**, no espaço de trabalho pessoal do Power BI. O endereço é do serviço Power BI e o acesso depende de autenticação e das permissões da conta; não é um link público de “Publicar na Web”.

O relatório possui duas páginas:

- **Evolução da Frota:** acompanhamento da frota no período e comparação por tipo de veículo, com indicadores em DAX.
- **Ranking Municipal:** maiores frotas municipais de 2025, filtro por UF e comparação entre as capitais e os municípios líderes.

## Perguntas da análise

1. Qual tipo de veículo mais cresceu entre dezembro de 2021 e dezembro de 2025, em quantidade e em percentual?
2. As capitais possuem as maiores frotas de seus respectivos estados?

## Fonte dos dados

**Senatran — estatísticas públicas da frota de veículos (Renavam).** Arquivo **“02 — Frota por Município e Tipo”**, referente a dezembro de cada ano.

| Referência | Arquivo oficial |
| --- | --- |
| Dezembro de 2021 | [Frota por Município e Tipo — 2021 (.xls)](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/estatisticas/renavam/2021/dezembro/frota-munic-modelo-dezembro-2021.xls/@@download/file) |
| Dezembro de 2022 | [Frota por Município e Tipo — 2022 (.xls)](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/estatisticas/renavam/2022/dezembro/frota_munic_modelo_dezembro_2022.xls/@@download/file) |
| Dezembro de 2023 | [Frota por Município e Tipo — 2023 (.xls)](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/estatisticas/renavam/2023/Dezembro/frota_munic_modelo_dezembro_2023.xls/@@download/file) |
| Dezembro de 2024 | [Frota por Município e Tipo — 2024 (.xlsx)](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/FrotapormunicipioetipoDezembro2024.xlsx/@@download/file) |
| Dezembro de 2025 | [Frota por Município e Tipo — 2025 (.xlsx)](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/arquivos-renavam-2025/FrotaporMunicipioetipoDEZEMBRO2025.xlsx/@@download/file) |

## Metodologia e limitações

- Utilizar a posição de dezembro de cada ano para manter o mesmo recorte temporal.
- Comparar os veículos por tipo e ano para calcular crescimento absoluto e percentual.
- Usar a base de dezembro de 2025 para classificar municípios e comparar as capitais dentro de cada UF.
- A base representa **frota registrada**, não veículos efetivamente em circulação nem novos emplacamentos durante o ano.
- Não realizar correspondências aproximadas entre municípios de anos diferentes: os arquivos apresentam diferenças de grafia e não possuem identificador municipal comum adequado para essa conciliação.
- Não somar a coluna **TOTAL** às colunas dos tipos de veículo, para evitar duplicação.
- Preservar registros sem município identificado nos totais estaduais e nacionais, quando aplicável, sem atribuí-los a uma cidade.
- Tratar o Distrito Federal separadamente no ranking municipal.

## Ferramentas

**Power BI • Power Query • DAX • Excel • Git e GitHub**

## Andamento

- [x] Definição do projeto e coleta dos dados.
- [x] Tratamento, consolidação e modelagem dos dados.
- [x] Criação dos indicadores e dashboard.
- [x] Publicação no serviço Power BI.
- [ ] Consolidação dos resultados e conclusões.
