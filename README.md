# Evolução da Frota Brasileira (2021–2025)

Projeto de Análise de Dados e Business Intelligence desenvolvido no Power BI, com dados públicos da Secretaria Nacional de Trânsito (Senatran).

## Acesse o projeto

- **[Explorar dashboard interativo](https://app.powerbi.com/view?r=eyJrIjoiZGZmZDUyMzctZjRkMi00NWZiLTk2MjYtNmYxMDQwNzcwZGMzIiwidCI6IjdiZjAxYzZhLWU2ZmItNDIxYS1iYmIyLWI5MGMzZWE4NjhmNyJ9)**
- **[Baixar arquivo Power BI (.pbix)](https://github.com/GustavoVieir4/dashboard-frota-brasileira/raw/refs/heads/main/evolucao-frota-brasileira.pbix)**

## Objetivo

Analisar a evolução da frota registrada no Brasil entre dezembro de 2021 e dezembro de 2025, identificando os tipos de veículo com maior crescimento e comparando a posição das capitais no ranking municipal de cada estado.

## Principais resultados

- A frota passou de 111,4 milhões para 129,1 milhões de veículos (+15,84%).
- Automóveis tiveram o maior crescimento absoluto, seguidos pelas motocicletas.
- Em 2025, 24 das 26 capitais estaduais lideravam a frota de seus estados. As exceções foram Vitória (ES) e Florianópolis (SC).

## Desenvolvimento

Coleta e consolidação de cinco bases anuais, tratamento dos dados no Power Query, modelagem, criação de indicadores DAX e desenvolvimento de duas páginas interativas: Evolução da Frota e Ranking Municipal.

Os dados representam a frota registrada, não necessariamente os veículos em circulação. O Distrito Federal foi tratado separadamente no ranking.

## Tecnologias

Power BI · Power Query · DAX · Excel · Git e GitHub

## Fonte dos dados

**Senatran — estatísticas públicas da frota de veículos (Renavam).** Arquivo **“02 — Frota por Município e Tipo”**, referente a dezembro de cada ano.

| Referência | Arquivo oficial |
| --- | --- |
| Dezembro de 2021 | [Frota por Município e Tipo — 2021 (.xls)](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/estatisticas/renavam/2021/dezembro/frota-munic-modelo-dezembro-2021.xls/@@download/file) |
| Dezembro de 2022 | [Frota por Município e Tipo — 2022 (.xls)](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/estatisticas/renavam/2022/dezembro/frota_munic_modelo_dezembro_2022.xls/@@download/file) |
| Dezembro de 2023 | [Frota por Município e Tipo — 2023 (.xls)](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/estatisticas/renavam/2023/Dezembro/frota_munic_modelo_dezembro_2023.xls/@@download/file) |
| Dezembro de 2024 | [Frota por Município e Tipo — 2024 (.xlsx)](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/FrotapormunicipioetipoDezembro2024.xlsx/@@download/file) |
| Dezembro de 2025 | [Frota por Município e Tipo — 2025 (.xlsx)](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/arquivos-renavam-2025/FrotaporMunicipioetipoDEZEMBRO2025.xlsx/@@download/file) |
