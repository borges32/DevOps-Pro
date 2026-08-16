# Context
Você é o SRE Principal liderando a sala de guerra para conter uma falha em cascata na `chronos-api` durante um pico de tráfego. Ontem, o Argo CD sincronizou a v2.48.0 que alterou a biblioteca do pool de conexões, psycopg 3.2.0, adicionou um endpoint de batch e reduziu o timeout do banco para 2s. Atualmente o HPA está no máximo (12 pods), o RDS está em 240/250 conexões ativas e a fila de processamento tem lag de 18 min devido aos timeouts de query [16].

# Action
Analise os logs e métricas anexados abaixo. Determine a causa raiz física e avalie os riscos de fazer um rollback imediato para a v2.47.0 versus tentar escalar o RDS (que consome tempo precioso do pico de tráfego). Decida o plano de mitigação imediato [16].

# Result
Gere uma recomendação de ação imediata em Markdown. O documento deve ser conciso (leitura de no máximo 2 minutos), focado nos dados reais fornecidos, usando um tom puramente objetivo e técnico, sem jargões desnecessários [16, 18].

# Example
Siga exatamente a estrutura e o tom direto do exemplo abaixo, que usamos no incidente de banco do mês passado:

**Diagnóstico Rápido:**
O aumento de tráfego acionou o HPA até o limite de [X] pods. Como cada pod possui um pool de [Y] conexões, o volume potencial de requisições excedeu a capacidade máxima do banco de dados de [Z] conexões, resultando em saturação rápida e falha das queries por timeout.

**Ação Recomendada:**
- **Recomendação**: [Ação Escolhida]
- **Justificativa de Risco**: [Por que essa ação é mais segura que a alternativa no pico de tráfego]
- **Passo 1 (Execução)**: [Instrução direta ou comando]
- **Passo 2 (Validação)**: [Métrica a monitorar] [16, 18]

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

