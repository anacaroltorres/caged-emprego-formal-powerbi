# Mercado de Trabalho Formal no Brasil (2013–2019)

Dashboard em Power BI com dados do CAGED para acompanhar o saldo de empregos formais (admissões menos demissões) entre janeiro de 2013 e setembro de 2019, comparando oito setores econômicos.

![Dashboard do emprego formal no Brasil](caged_img.png)

## Principais resultados

> **Sobre os dados:** a análise usa a série **sem ajustes**, que não inclui declarações enviadas fora do prazo. Na série com ajustes, o saldo do período é de **-6.932** vagas, quase neutro.

- **Saldo acumulado:** -1.119.011 vagas formais na série sem ajustes.
- **Anos críticos:** 2015 e 2016 somaram cerca de 3 milhões de vagas fechadas.
- **Recuperação parcial:** o saldo voltou a ser positivo em 2018, sem compensar as perdas anteriores.
- **Destaque positivo:** Serviços, com +758 mil vagas.
- **Setores mais afetados:** Indústria de Transformação (-927 mil) e Construção Civil (-888 mil).
- **Sazonalidade:** quedas fortes em todos os meses de dezembro de 2013 a 2018.

| Ano | Saldo |
|---|---|
| 2013 | 730.687 |
| 2014 | 152.714 |
| 2015 | -1.625.551 |
| 2016 | -1.371.363 |
| 2017 | -123.429 |
| 2018 | 421.078 |
| 2019 (até setembro) | 696.853 |
| **Total** | **-1.119.011** |

## Dados e ferramentas

- **Fonte:** Cadastro Geral de Empregados e Desempregados (CAGED), [Ministério do Trabalho e Emprego](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/caged). Arquivo `4-tabelas.xls`, Tabela 10.
- **Ferramentas:** Power BI Desktop, Power Query e DAX.

## Setores analisados

| Setor | Exemplos |
|---|---|
| Extrativa Mineral | Mineração, petróleo e gás |
| Indústria de Transformação | Alimentos, veículos, roupas, químicos |
| S.I.U.P. (Serviços Industriais de Utilidade Pública) | Energia elétrica, gás, água e esgoto |
| Construção Civil | Obras de edifícios e infraestrutura |
| Comércio | Varejo e atacado |
| Serviços | Saúde, educação, transporte, alimentação, bancos |
| Administração Pública | Órgãos públicos (apenas vínculos pela CLT) |
| Agropecuária | Agricultura, pecuária e pesca |

## Como foi feito

### 1. Tratamento no Power Query

- Remoção de linhas nulas, títulos, rodapés e da coluna *Total das Atividades*, para não duplicar valores.
- Promoção da linha de cabeçalho e ajuste dos tipos das colunas.
- **Unpivot** para transformar os setores em linhas.

A tabela final, `emprego_2013_2019`, tem 648 linhas e 3 colunas: `mes_ano`, `setor` e `saldo`.

### 2. Modelagem e DAX

Tabela `calendario` relacionada à base (um para muitos):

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

Medidas com `SUM` e `CALCULATE`:

```dax
saldo_total = SUM(emprego_2013_2019[saldo])

saldo_servicos = CALCULATE([saldo_total], emprego_2013_2019[setor] = "Serviços")

saldo_construcao = CALCULATE([saldo_total], emprego_2013_2019[setor] = "Const. Civil")
```

### 3. Visual e interações

- **Barras por setor:** verde (`#43AA8B`) para saldo positivo e vermelho (`#DB504A`) para negativo.
- **Linha temporal:** evolução mensal de 2013 a 2019.
- **Cartão Saldo Nacional:** total do período, fixo mesmo com o filtro.
- **Filtro de setor:** menu suspenso que atua apenas sobre o gráfico de linha.
