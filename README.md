# desafio-mais-robotic
# Desafio de Análise de Dados — Equipe `top`

## Integrantes
- Flavio Silva Santos
- Maycon Santos Silveira

## 1. A base escolhida
Utilizamos a base `dados/pedidos_delivery.csv` (502 linhas), com dados de pedidos de delivery (dia da semana, hora, categoria, uso de cupom, ocorrência de chuva e valor do pedido), mantida sem alterações na pasta `dados/`.

## 2. Perguntas investigadas
1. **Em quais dias da semana e horários o delivery recebe mais pedidos?** (Para escalar cozinha e entregadores nos picos).
2. **Quais categorias geram maior receita total e maior ticket médio?** (Para priorizar estoque, destaque e combos).
3. **Clientes que usam cupom gastam mais por pedido do que clientes que não usam cupom?** (Comparação de dois grupos com teste de hipótese para avaliar cupons).

## 3. Principais conclusões
- Maior concentração de pedidos no fim de semana e no período noturno.
- Categorias de maior receita concentram o faturamento da operação.
- Teste de hipótese (`Mann-Whitney U`) com `valor-p < 0,05` indica diferença estatisticamente significativa entre pedidos com e sem cupom.
