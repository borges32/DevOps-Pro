# Task
Elabore uma análise técnica rápida de causa raiz (RCA) e plano de contingência para o incidente crítico de esgotamento de conexões na `chronos-api` [7].

# Action
Analise os logs e as métricas fornecidas abaixo. Realize os seguintes passos na sua análise:
1. Faça o cálculo matemático: multiplique o número máximo de réplicas ativas pelo HPA (12 pods) pelo limite de conexões definido na configuração do pool (`max=20`). Compare esse resultado com o limite físico do RDS PostgreSQL Ledger (250 conexões) e as conexões ativas atuais (240).
2. Avalie qual das alterações feitas no deploy da v2.48.0 (novo endpoint `/v2/transactions/batch`, nova biblioteca interna de pool, psycopg 3.2.0 ou a redução de timeout para 2s) é o gatilho provável da exaustão de conexões.
3. Compare o risco e a eficácia de estancar o gargalo aplicando um rollback para a v2.47.0 contra a alternativa de escalar verticalmente o banco de dados (que exige tempo de provisionamento e possível reinicialização do RDS) [7, 9].

# Goal
O objetivo é fornecer um direcionamento técnico para que o Doc Brown decida com segurança em até 20 minutos qual ação mitiga o incidente com menor risco de downtime, restaurando o SLA de latência (p99 < 500ms) e reduzindo a taxa de erros de 11.7% para zero [7, 8].

# Dados do Incidente
- Deploy Anterior (v2.47.0 -> v2.48.0):
  * Adicionado endpoint POST /v2/transactions/batch
  * Refatorado cliente do Ledger (pool de conexoes movido para nova biblioteca interna)
  * Bump de psycopg 3.1.18 -> 3.2.0
  * Reduzido timeout do Ledger de 5s para 2s
- Métricas nos últimos 30 min:
  * 13:30 UTC: Latência p99 = 420ms | Req/s = 1200 | Erros = 0.2%
  * 14:20 UTC: Latência p99 = 8100ms | Req/s = 2650 | Erros = 11.7%
- Logs do Pod:
  * [ERROR] [ledger-client] connection pool exhausted (max=20, active=20, waiting=147)
  * [WARN] [ledger-client] query timeout after 2000ms: SELECT ... FROM transactions WHERE ...
  * [ERROR] [handler] POST /v2/transactions/batch failed: context deadline exceeded
  * [WARN] [circuit-breaker] ledger-client OPEN (threshold 50%, current 87%)
- Estado do Reactor: 50.127 mensagens acumuladas, crescendo a ~800/min. Lag atual de 18 min.
- Estado do Cluster: 12/12 pods running (HPA no máximo). CPU médio: 62%. Memória média: 71%. Conexões ativas no Ledger: 240/250 (limite RDS).

