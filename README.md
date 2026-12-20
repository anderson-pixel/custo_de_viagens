# Planejamento de Custos de Viagens (2026–2030)

Planilha em Excel/Google Sheets para planejar 52 viagens a 11 destinos, comparando o **custo previsto** com o **orçamento** de cada uma e mostrando quanto poupar por ano.

## Preview

<img width="1278" height="447" alt="image" src="https://github.com/user-attachments/assets/f1ea014c-018c-4cc3-be3f-b2638747bc50" />
<img width="633" height="301" alt="image" src="https://github.com/user-attachments/assets/23584cbb-be09-4a58-8405-d53cd9b180fe" />
<img width="1103" height="482" alt="image" src="https://github.com/user-attachments/assets/8d3f8682-8ec7-4ab0-9f8d-0dcf204e6dc6" />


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
