# Evolução da Frota Brasileira (2021–2025)

## Sobre o projeto

Projeto de **análise de dados e Business Intelligence** sobre a evolução da frota de veículos registrada no Brasil entre **dezembro de 2021 e dezembro de 2025**, com dados públicos da **Secretaria Nacional de Trânsito (Senatran)**.

Os cinco arquivos anuais de **Frota por Município e Tipo** foram importados no Power BI e preparados no Power Query, com verificações de valores nulos, duplicidades e tipos de dados, consolidação das bases e criação dos relacionamentos.

## Dashboard

Relatório desenvolvido no Power BI com duas páginas: **Evolução da Frota** e **Ranking Municipal**. Os resumos visuais abaixo foram produzidos a partir dos resultados das planilhas originais; não são capturas de tela do relatório.

![Evolução da frota brasileira](imagens/evolucao-frota.svg)

![Ranking municipal](imagens/ranking-municipal.svg)

O relatório interativo foi publicado no serviço Power BI em 07/12/2026, mas exige autenticação e permissões. O arquivo PBIX para download e as capturas do relatório ainda serão adicionados ao repositório.

## Resultados e conclusões

A frota registrada aumentou de **111.446.870** veículos em dezembro de 2021 para **129.102.214** em dezembro de 2025: crescimento de **17.655.344 veículos (+15,84%)**.

| Ano | Frota registrada |
| --- | ---: |
| 2021 | 111.446.870 |
| 2022 | 115.116.532 |
| 2023 | 119.227.657 |
| 2024 | 123.974.520 |
| 2025 | 129.102.214 |

**Crescimento por tipo de veículo:** os automóveis apresentaram o maior aumento absoluto (+5.381.596; +9,08%), seguidos pelas motocicletas (+5.165.997; +20,89%). A categoria Outros apresentou o maior crescimento percentual (+1.311,16%), de 23.437 para 330.734 veículos. A elevada variação relativa deve ser interpretada considerando a base inicial reduzida e possíveis mudanças de classificação, não demonstradas pelos dados agregados.

**Ranking municipal:** em dezembro de 2025, 24 das 26 capitais estaduais (92,31%) possuíam a maior frota de seu estado. As exceções foram:

| UF | Município líder | Frota do líder | Capital | Frota da capital | Posição da capital |
| --- | --- | ---: | --- | ---: | ---: |
| ES | Vila Velha | 286.042 | Vitória | 223.530 | 3ª |
| SC | Joinville | 516.954 | Florianópolis | 431.673 | 2ª |

O Distrito Federal foi tratado separadamente. Os totais de cada registro municipal foram conferidos com a soma dos 21 tipos de veículo nas cinco planilhas. Os resultados acima foram calculados diretamente a partir das fontes originais, sem cruzamento de nomes municipais entre anos.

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
- [x] Consolidação dos resultados e conclusões.
- [ ] Inclusão do PBIX final e das capturas do Power BI no GitHub.
