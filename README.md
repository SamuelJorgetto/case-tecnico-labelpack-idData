# case-tecnico-labelpack-idData
Case Engenharia de Dados, tratamento e modelagem de Dados

Case LabelPack — Pipeline 100% SQL
Documentação do caso "relatório de vendas por região abaixo do fechamento financeiro" (outubro/2026) e do pipeline corrigido.

As células deste notebook
Bronze — ingestão bruta do volume (SQL) — cria as tabelas labelpack_vendas_brz, labelpack_clientes_brz e labelpack_fechamento_brz lendo os CSVs direto do volume com read_files. Guarda os dados como chegaram, sem limpar: inclusive o reenvio duplicado do dia 15 e os 6 clientes duplicados. Resultado: 1.168 linhas de venda (1.120 pedidos únicos) e 186 linhas de cliente (180 únicos).

Silver — dedup e filtro de status (SQL) — é aqui que as correções de negócio moram. Cria labelpack_vendas_slv: pedidos únicos FATURADOS (dedup por pedido_id com QUALIFY + upper(status), indiferente à caixa) e labelpack_clientes_slv: um cliente por linha, com a região da data_atualizacao mais recente. Resultado: 1.058 pedidos faturados únicos, 180 clientes.

Gold — relatório por região (SQL) — cria labelpack_relatorio_outubro_gld: receita faturada por região, juntando vendas × clientes. É o número que o relatório mensal deve reportar daqui pra frente.
Diagnóstico (SQL) — compara o relatório ANTIGO (saída do pipeline bugado) com o fechamento e mostra a magnitude do problema por região: 13,8% a 21,8% abaixo.

Resolução — antes vs depois (md) — tabela consolidada: relatório antigo × pipeline corrigido × fechamento. O erro cai de 16% para 1,5%, e Nordeste e Norte passam a bater centavo a centavo.
Validação (SQL) — reconciliação formal do Gold vs fechamento: 2 de 5 regiões exatas, gap total de −283.901,81 (as vendas do dia 31 que não chegaram).

Guard — gate de completude (SQL) — verifica se todos os arquivos do mês chegaram (dias recebidos vs dias esperados) ANTES de gerar o relatório. Para outubro: 30 recebidos vs 31 esperados → "FALTAM ARQUIVOS". Trocar o mês em inicio a cada rodada.

Conclusão (md) — as três respostas do case: o que aconteceu (5 causas), o número correto de outubro (o do fechamento) e as garantias para novembro, além das recomendações de migração para o Databricks.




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


IA - Uso de IA no projeto foi usada principalmente para ajudar a criação do README eficiente e  como copiloto na investigação do problema, organização do raciocínio analítico e avaliação de possíveis abordagens para a solução. Tendo assim uma visão / copiloto para a agilidade e pensamento da solução analítica. 
