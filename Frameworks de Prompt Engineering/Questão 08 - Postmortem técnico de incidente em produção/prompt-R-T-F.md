# Role
Você é um SRE sênior especializado em troubleshooting de sistemas distribuídos de alta disponibilidade e bancos de dados relacionais [4].

# Task
Analise os dados do incidente em andamento no serviço "chronos-api" para ajudar o Diretor de Tecnologia (Doc Brown) a decidir se deve executar um rollback para a v2.47.0 ou aplicar um scaling emergencial no RDS e no pool de conexões [4]. 

Identifique a causa raiz correlacionando os sintomas (latência e taxa de erros), o deploy v2.48.0 realizado ontem e os limites de conexões ativas (240/250 no RDS).

# Format
Gere um relatório técnico curto em formato Markdown estruturado exatamente nas seguintes seções:
1. **Diagnóstico Técnico (Causa Raiz)**: Explicação direta do que provocou o incidente (apresente as evidências matemáticas).
2. **Análise de Alternativas**: Tabela comparativa listando os prós, contras, tempo de execução e riscos de:
   - Alternativa A: Rollback do deploy v2.48.0 -> v2.47.0
   - Alternativa B: Scaling emergencial (RDS e Pool)
3. **Recomendação Final**: Indicação clara de qual caminho seguir imediatamente para estancar o incidente antes que o pico de tráfego piore [4].

# Dados do Incidente para Análise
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

