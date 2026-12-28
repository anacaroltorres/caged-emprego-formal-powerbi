# Mercado de Trabalho Formal no Brasil (2013–2019)

Análise exploratória dos dados do CAGED utilizando Power BI, com foco na evolução do saldo de empregos formais no Brasil entre janeiro de 2013 e setembro de 2019. O projeto compara oito setores econômicos, identifica tendências ao longo do período e observa os efeitos da recessão econômica de 2015–2016 sobre o mercado de trabalho.

![Dashboard do emprego formal no Brasil](caged_img.png)

## Principais resultados

- **Saldo acumulado:** -1.119.011 vagas formais no período analisado.
- **Recessão de 2015–2016:** aproximadamente 3 milhões de vagas encerradas. O saldo voltou a ser positivo em 2018, mas não foi suficiente para recuperar as perdas anteriores.
- **Setores mais afetados:** Indústria de Transformação (-927 mil) e Construção Civil (-888 mil).
- **Destaque positivo:** o setor de Serviços apresentou saldo acumulado de +758 mil vagas.
- **Sazonalidade:** dezembro apresentou quedas expressivas no saldo de empregos, inclusive em anos com resultado positivo.

**Nota sobre os dados:** os resultados acima utilizam a série sem ajustes, que não considera declarações realizadas fora do prazo. Na série com ajustes, o saldo acumulado do período é de -6.932 vagas. Apesar da diferença no resultado total, a retração de 2015–2016 continua visível na evolução mensal.

## Desenvolvimento

### Tratamento dos dados
- Importação e tratamento da base no Power Query.
- Remoção de linhas nulas, cabeçalhos extras e coluna de total.
- Aplicação de *Unpivot* para transformar os setores, originalmente distribuídos em colunas, em registros de uma única coluna.
- Organização da tabela final `emprego_2013_2019`, com 648 registros e três campos: `mes_ano`, `setor` e `saldo`.

### Modelagem
- Criação de uma tabela calendário (`calendario`).
- Relacionamento entre calendário e tabela de empregos, com cardinalidade de um para muitos (1:N).

### Análise e visualização
- Criação de medidas DAX utilizando `SUM` e `CALCULATE`.
- Comparação da evolução mensal do saldo de empregos entre os setores.
- Análise do saldo acumulado e do desempenho setorial.
- Configuração das interações entre os visuais: o filtro de setor afeta o gráfico de linhas, enquanto o cartão geral e o gráfico de barras permanecem fixos.

## Setores analisados

1. Agropecuária
2. Extrativa Mineral
3. Indústria de Transformação
4. Serviços Industriais de Utilidade Pública (S.I.U.P.)
5. Construção Civil
6. Comércio
7. Serviços
8. Administração Pública

## DAX

### Tabela calendário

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

## Ferramentas

- Power BI
- Power Query
- DAX

## Fonte dos dados

- **Base:** Cadastro Geral de Empregados e Desempregados (CAGED) — Ministério do Trabalho e Emprego.
- **Arquivo:** `4-tabelas.xls`, Tabela 10.
- **Portal:** [CAGED — Ministério do Trabalho e Emprego](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/caged)
