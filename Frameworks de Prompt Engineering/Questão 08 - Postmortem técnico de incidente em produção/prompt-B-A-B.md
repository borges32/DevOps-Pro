# Before
Estamos no meio de um incidente grave em produção sob pico de tráfego após o deploy v2.48.0 ontem. Os sintomas são:
- Latência p99 explodiu para 8100ms e a taxa de erros está em 11.7%.
- Logs indicam que o pool de conexões do cliente Ledger está esgotado (max=20, active=20, com 147 threads em espera) e as queries estão estourando o timeout reduzido de 2s.
- O circuit-breaker do ledger-client abriu (OPEN 87%), gerando erros em cascata no reactor.
- Temos 50.127 mensagens acumuladas no Reactor crescendo a 800/min com lag de 18 min.
- O cluster Kubernetes já escalou ao máximo (12/12 pods) e o banco de dados Ledger está no seu limite máximo absoluto de conexões (240/250 ativas no RDS). O Doc Brown precisa decidir a mitigação em 20 minutos [11, 13].

# After
Queremos que a `chronos-api` volte a operar dentro do SLA saudável (latência p99 < 500ms, taxa de erro < 0.1%), as conexões ativas ao banco de dados Ledger retornem a um limite seguro e estável, o lag do Reactor seja completamente drenado, e o Doc Brown receba uma recomendação técnica precisa e livre de riscos para reestabelecer o ecossistema [11, 13].

# Bridge
Aja como um Arquiteto de Sistemas e SRE Sênior. Crie uma ponte estruturada de curtíssimo prazo para nos levar do estado de colapso (Before) ao estado de estabilidade (After) [11]. Sua ponte deve fornecer:
1. **Análise de Causa Primária**: Correlacione o limite de conexões do RDS (250) com o tamanho do pool (12 pods * 20 max = 240) e o novo timeout (2s). Explique matematicamente o gargalo.
2. **Plano de Contingência de 20 minutos**: Uma análise comparativa fundamentada recomendando o rollback para a v2.47.0 ou o scaling emergencial. Forneça os passos técnicos exatos para executar a alternativa recomendada, mitigando riscos de degradação adicional [11, 14].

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
