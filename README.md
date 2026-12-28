# Mercado de Trabalho Formal no Brasil (2013–2019)

Análise em Power BI do saldo de empregos formais no Brasil (CAGED) entre janeiro de 2013 e setembro de 2019, comparando o desempenho dos 8 setores econômicos ao longo do tempo e destacando o impacto da recessão de 2015–2016.
![Dashboard do emprego formal no Brasil](caged_img.png)

## Resultados

- **Saldo acumulado:** -1.119.011 vagas formais (2013 a set/2019).
- **2015–2016:** cerca de 3 milhões de vagas fechadas. O saldo volta a ficar positivo em 2018, mas sem compensar a perda.
- **Setores:** Indústria de Transformação (-927 mil) e Construção Civil (-888 mil) puxaram a queda. Serviços ficou positivo (+758 mil).
- **Sazonalidade:** queda forte todo dezembro, mesmo em anos de alta.

**Ressalva:** os dados usados são da série sem ajustes (não inclui declarações fora do prazo). Na série com ajustes, o saldo total cai para -6.932 — a crise de 2015–2016 continua, mas o acumulado do período fica quase zerado.

## O que foi feito

- **Power Query:** remoção de linhas nulas, cabeçalhos extras e coluna de total; *Unpivot* dos setores em linhas (tabela final `emprego_2013_2019` com 648 linhas: `mes_ano`, `setor`, `saldo`).
- **Modelo:** tabela `calendario` relacionada à base (1 para muitos).
- **DAX:** medidas com `SUM` e `CALCULATE`.
- **Interações:** o filtro de setor afeta apenas o gráfico de linhas; o cartão geral e o gráfico de barras ficam fixos.
  
**Setores analisados:** Agropecuária, Extrativa Mineral, Indústria de Transformação, Serviços Industriais de Utilidade Pública (S.I.U.P.), Construção Civil, Comércio, Serviços e Administração Pública.

## DAX utilizado no projeto

**Tabela calendário**
```dax
calendario =
ADDCOLUMNS(
    CALENDAR(DATE(2013,1,1), DATE(2019,12,31)),
    "Ano", YEAR([Date]),
    "Mes_Num", MONTH([Date]),
    "Mes", FORMAT([Date], "mmm"),
    "Trimestre", "T" & QUARTER([Date])
)

```
## Fonte

- **Base:** Cadastro Geral de Empregados e Desempregados (CAGED) — Ministério do Trabalho e Emprego
- **Arquivo:** `4-tabelas.xls`, Tabela 10
- **Link:** https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/caged
