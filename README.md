# Planejamento de Custos de Viagens (2026–2030)

Planilha em Excel/Google Sheets para planejar 52 viagens a 11 destinos, comparando o **custo previsto** com o **orçamento** de cada uma e mostrando quanto poupar por ano.

## Preview

![Custo x Orçamento por Destino](screenshots/grafico-custo-orcamento-destino.png)
![Custo Planejado por Ano](screenshots/grafico-custo-por-ano.png)
![Distribuição dos Custos por Categoria](screenshots/grafico-distribuicao-categorias.png)

## Estrutura

| Aba | Conteúdo |
|---|---|
| **Viagens** | Dados de cada viagem: destino, ano, transporte, viajante, custo, orçamento, poupança por ano e indicador de orçamento |
| **Custos Detalhados** | Custo de cada viagem dividido em 6 categorias |
| **Gráficos** | Resumo por destino, ano e categoria, com os 3 gráficos acima |

## Principais resultados

- **Custo total:** R$ 659.450 contra um orçamento de R$ 751.000.
- **Destino mais caro:** Tóquio (R$ 196.600).
- **Acima do orçamento:** Florença e Lisboa (por pouco, no caso de Lisboa).
- **Ano de maior gasto:** 2028 (R$ 194.740).
- **Categorias:** transporte (31,7%) e hospedagem (27,5%) somam 59% do total.

## Como funciona

- Fórmulas como `SUMIF`, `INDEX/MATCH`, `IF` e `IFERROR` consolidam os dados automaticamente.
- O ID de cada viagem é gerado por fórmula (país, ano, destino, transporte e número).
- A coluna **Dentro do Orçamento?** marca cada viagem como `S` ou `Acima`.
- A **Poupança / Ano** indica quanto guardar por ano até a data da viagem.
- Uma célula de **conferência** compara a soma das categorias com o custo total e deve ficar em zero.

## Ferramentas

Excel · Google Sheets
