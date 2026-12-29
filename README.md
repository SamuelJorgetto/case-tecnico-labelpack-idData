# case-tecnico-labelpack-idData
Case Engenharia de Dados, tratamento e modelagem de Dados

Case LabelPack — Pipeline 100% SQL
Recriação completa do pipeline de vendas por região em SQL puro, materializando cada camada como tabela no Unity Catalog (workspace.default):

Bronze — ingestão bruta dos CSVs do volume (inclui o reenvio do dia 15 e os clientes duplicados)
Silver — dedup por pedido_id, status case-insensitive, cliente com região mais recente
Gold — relatório de receita faturada por região (outubro/2026)
Validação — comparação com o fechamento financeiro (fonte da verdade)
