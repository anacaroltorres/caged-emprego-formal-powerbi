# Mercado de Trabalho Formal no Brasil (2013–2019)

Análise do saldo de empregos formais no Brasil com base nos dados do CAGED, entre janeiro de 2013 e setembro de 2019. O painel apresenta a evolução mensal dos oito setores econômicos e permite acompanhar as mudanças no mercado de trabalho durante o período, especialmente na recessão de 2015–2016.

![Dashboard do emprego formal no Brasil](caged_img.png)

## Principais resultados

- **Saldo acumulado:** -1.119.011 vagas formais entre janeiro de 2013 e setembro de 2019.
- **Recessão de 2015–2016:** cerca de 3 milhões de vagas encerradas. O saldo voltou a ser positivo em 2018, mas não foi suficiente para recuperar as perdas dos anos anteriores.
- **Setores:** Indústria de Transformação (-927 mil) e Construção Civil (-888 mil) apresentaram os maiores saldos negativos. Serviços foi o único dos três setores destacados com resultado positivo, de +758 mil vagas.
- **Sazonalidade:** dezembro apresenta quedas recorrentes no saldo de empregos, inclusive em anos com resultado positivo no acumulado.

**Nota sobre os dados:** a análise utiliza a série sem ajustes do CAGED, que não inclui declarações enviadas fora do prazo. Na série com ajustes, o saldo acumulado do período é de -6.932 vagas. Embora o resultado total seja bastante diferente, a queda de 2015–2016 também aparece na evolução mensal dessa série.

## Tratamento e organização dos dados

**Power Query**
- Remoção de linhas nulas, cabeçalhos extras e coluna de total.
- Uso de *Unpivot* para reorganizar os setores, que estavam separados em colunas, em uma única coluna.
- A tabela resultante, `emprego_2013_2019`, possui 648 registros e três colunas: `mes_ano`, `setor` e `saldo`.

**Modelagem e visualização**
- Criação da tabela `calendario` e relacionamento de um para muitos (1:N) com a tabela principal.
- Criação de medidas DAX com `SUM` e `CALCULATE`.
- Ajuste das interações entre os visuais: o filtro de setor altera apenas o gráfico de linhas, enquanto o cartão de saldo nacional e o comparativo setorial permanecem fixos.

**Setores analisados:** Agropecuária, Extrativa Mineral, Indústria de Transformação, Serviços Industriais de Utilidade Pública (S.I.U.P.), Construção Civil, Comércio, Serviços e Administração Pública.

## DAX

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

**Medidas**
```dax
saldo_total = SUM(emprego_2013_2019[saldo])

saldo_servicos = CALCULATE([saldo_total], emprego_2013_2019[setor] = "Serviços")

saldo_construcao = CALCULATE([saldo_total], emprego_2013_2019[setor] = "Const. Civil")
```

## Ferramentas e fonte

- **Ferramentas:** Power BI, Power Query e DAX.
- **Base:** Cadastro Geral de Empregados e Desempregados (CAGED) — Ministério do Trabalho e Emprego.
- **Arquivo:** `4-tabelas.xls`, Tabela 10.
- **Link:** [Portal do CAGED](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/caged)
