# case-tecnico-labelpack-idData
Case Engenharia de Dados, tratamento e modelagem de Dados

Case LabelPack — Pipeline 100% SQL
Recriação completa do pipeline de vendas por região em SQL puro, materializando cada camada como tabela no Unity Catalog (workspace.default):

Bronze — ingestão bruta dos CSVs do volume (inclui o reenvio do dia 15 e os clientes duplicados)
Silver — dedup por pedido_id, status case-insensitive, cliente com região mais recente
Gold — relatório de receita faturada por região (outubro/2026)
Validação — comparação com o fechamento financeiro (fonte da verdade)




%md
## Resolução — antes vs depois

Mesma tabela do diagnóstico, agora com o pipeline corrigido lado a lado: o erro de **16%** cai pra **1,5%**, e 2 das 5 regiões passam a bater centavo a centavo com o fechamento.

| Região | Relatório antigo | Pipeline corrigido | Fechamento | Erro antes | Erro depois |
|---|---|---|---|---|---|
| Sudeste | 7.563.634,05 | 8.653.010,61 | 8.776.479,92 | −13,8% | −1,4% |
| Sul | 3.528.544,19 | 4.181.202,13 | 4.258.724,02 | −17,1% | −1,8% |
| Nordeste | 2.188.821,09 | 2.591.981,27 | 2.591.981,27 | −15,6% | **0%** |
| Centro-Oeste | 1.302.828,64 | 1.582.849,10 | 1.665.759,71 | −21,8% | −5,0% |
| Norte | 1.026.880,88 | 1.301.655,17 | 1.301.655,17 | −21,1% | **0%** |
| **Total** | **15.610.708,85** | **18.310.698,28** | **18.594.600,09** | **−16,0%** | **−1,5%** |

O que restou (−1,5%) não é erro de cálculo: são as vendas do dia 31/10, cujo arquivo nunca chegou ao volume (detalhes na Conclusão).
