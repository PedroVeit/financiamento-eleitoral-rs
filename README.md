# Vigilância Sindrômica — Banco Histórico OPAS (Porto Alegre)

Pipeline em R/RStudio para reproduzir e atualizar um painel de vigilância
sindrômica a partir dos registros assistenciais do Banco Histórico OPAS,
gerando gráficos que alimentam uma apresentação (PowerPoint) e um relatório (Word).

**Período monitorado:** janeiro/2022 até a data mais recente do banco.
**Fonte:** Banco Histórico OPAS — Porto Alegre.

> ⚠️ **Dados não são versionados.** O `relato` (anamnese em texto livre) contém
> dados pessoais de saúde. Nenhum banco, exportação de dados ou credencial de
> conexão deve ser commitado. Ver `.gitignore`.

## Estrutura

- `vigilancia_sindromica.R` — script principal (Bloco 0 + gráficos 1–8).
- `sarampo_graficos.R` — bloco de síndrome de sarampo (gráficos 9–11).
- `README.md`, `.gitignore`.

## Requisitos

- R (≥ 4.x) e RStudio.
- Pacotes: `tidyverse`, `zoo`, `Rnssp` (via `remotes::install_github("cdcgov/Rnssp")`).
- Acesso ao PostgreSQL (via DBeaver) com a tabela `opas_historico_total`.

## Síndromes monitoradas

| Síndrome | Definição sindrômica (após remoção de negações) |
|---|---|
| Respiratória | febre **E** (tosse \| dor de garganta \| dispneia \| cianose \| insuf. resp.) |
| Arbovirose | **sem** tosse **E** febre **E** ≥2 de: dor retro-orbital, cefaleia, exantema, mialgia, artrite, artralgia |
| Sarampo (suspeita) | febre **E** exantema **E** (tosse \| coriza \| conjuntivite) |

## Como rodar

1. Conectar ao banco e carregar `opas_historico_total`.
2. Rodar `vigilancia_sindromica.R` (Bloco 0 define o dicionário de negação — necessário para os demais).
3. Rodar `sarampo_graficos.R`.
4. Exportar os PNGs e atualizar o `.pptx` / `.docx`.

## Autores

- Pedro
- [colega]
