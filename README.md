# Evolução da Frota Brasileira (2021–2025)

## Sobre o projeto

Este projeto de **análise de dados e Business Intelligence** tem como objetivo estudar a evolução da frota de veículos registrada no Brasil entre **dezembro de 2021 e dezembro de 2025**, utilizando dados públicos disponibilizados pela **Secretaria Nacional de Trânsito (Senatran)**.

A análise usa as planilhas **“02 — Frota por Município e Tipo”** de cada ano. Elas apresentam informações por unidade da federação (UF), município e tipo de veículo, permitindo estudar tanto a evolução da frota nacional quanto a distribuição dos veículos entre municípios.

O projeto será desenvolvido no **Power BI**, com apoio do **Power Query** para preparação dos dados e de **DAX** para os indicadores. Este repositório documentará as fontes, as decisões de tratamento, os resultados e as visualizações conforme forem produzidos.

## Perguntas que o projeto pretende responder

1. **Qual tipo de veículo mais cresceu de dezembro de 2021 para dezembro de 2025?** Comparar o aumento absoluto (número de veículos) e o crescimento percentual de cada categoria.
2. **As capitais possuem as maiores frotas de veículos de seus respectivos estados?** Usar principalmente os dados de dezembro de 2025 para identificar o município com maior frota em cada UF, verificar a posição da capital e destacar eventuais exceções.

## Fonte dos dados

**Fonte oficial:** Senatran — estatísticas públicas da frota de veículos (Renavam). Em cada ano, foi selecionado o arquivo **“02 — Frota por Município e Tipo”**, referente a **dezembro**.

| Ano de referência | Arquivo oficial |
| --- | --- |
| Dezembro de 2021 | [Frota por Município e Tipo — 2021 (.xls)](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/estatisticas/renavam/2021/dezembro/frota-munic-modelo-dezembro-2021.xls/@@download/file) |
| Dezembro de 2022 | [Frota por Município e Tipo — 2022 (.xls)](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/estatisticas/renavam/2022/dezembro/frota_munic_modelo_dezembro_2022.xls/@@download/file) |
| Dezembro de 2023 | [Frota por Município e Tipo — 2023 (.xls)](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/estatisticas/renavam/2023/Dezembro/frota_munic_modelo_dezembro_2023.xls/@@download/file) |
| Dezembro de 2024 | [Frota por Município e Tipo — 2024 (.xlsx)](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/FrotapormunicipioetipoDezembro2024.xlsx/@@download/file) |
| Dezembro de 2025 | [Frota por Município e Tipo — 2025 (.xlsx)](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/arquivos-renavam-2025/FrotaporMunicipioetipoDEZEMBRO2025.xlsx/@@download/file) |

As publicações também podem ser consultadas nas [estatísticas de frota da Senatran para 2021](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/frota-de-veiculos-2021), [2022](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/frota-de-veiculos-2022), [2023](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/frota-de-veiculos-2023), [2024](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/frota-de-veiculos-2024) e [2025](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-Senatran/frota-de-veiculos-2025).

## Preparação e modelagem dos dados

Os cinco arquivos anuais foram importados para o Power BI e tratados com o Power Query. Foram realizadas verificações de valores nulos, duplicidades e tipos de dados, além da consolidação das bases e da criação dos relacionamentos entre a tabela fato e as dimensões de ano e UF.

## Metodologia prevista

- Utilizar sempre a posição de **dezembro** de cada ano para manter o mesmo recorte temporal.
- Somar os veículos por tipo e ano em nível nacional para calcular crescimento absoluto e percentual.
- Utilizar a coluna de total de veículos de **dezembro de 2025** para classificar os municípios dentro de cada UF e comparar o município líder com a capital.
- Documentar as verificações de qualidade, as limitações e os resultados antes da publicação do dashboard.

## Limitações dos dados

- A base representa a **frota registrada** em cada data de referência. Não mede diretamente veículos em circulação nem novos emplacamentos durante o ano.
- Os arquivos não apresentam um identificador municipal comum adequado para conciliar automaticamente os registros entre anos, e existem diferenças de grafia nos nomes dos municípios. Por isso, **não serão feitas correspondências aproximadas entre municípios de anos diferentes**. A comparação das capitais será feita principalmente com a base de 2025, verificando os nomes relevantes dentro de cada UF.
- A coluna **TOTAL** e as colunas dos tipos de veículo não devem ser somadas em conjunto, pois isso duplicaria a contagem.
- Registros sem município identificado serão preservados nos totais estaduais e nacionais, quando aplicável, mas não atribuídos arbitrariamente a uma cidade.
- O Distrito Federal será tratado separadamente na comparação com capitais estaduais.

## Ferramentas

**Power BI • Power Query • DAX • Excel • Git e GitHub**

## Andamento

🚧 **Projeto em desenvolvimento.**

- [x] Definição do projeto e coleta dos dados.
- [x] Tratamento, consolidação e modelagem dos dados.
- [ ] Criação dos indicadores e dashboard.
- [ ] Resultados e conclusões.
