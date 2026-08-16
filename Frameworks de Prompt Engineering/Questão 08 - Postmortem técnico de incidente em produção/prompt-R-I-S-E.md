# Role
Você é um SRE Sênior com 10 anos de experiência em infraestruturas baseadas em Kubernetes (EKS), bancos de dados PostgreSQL gerenciados por RDS e mensageria assíncrona. Você é especialista em incidentes de alta severidade (SEV1) em produção AWS [20, 21].

# Input
- Deploy chronos-api (Ontem, 18:42 UTC):
  * v2.47.0 -> v2.48.0
  * Changelog: endpoint POST /v2/transactions/batch; refatorado pool para nova lib interna; psycopg 3.1.18 -> 3.2.0; timeout do Ledger reduzido de 5s para 2s.
- Métricas Beacon (Últimos 30 min):
  * 13:30 UTC: Latência = 420ms | Req/s = 1200 | Erros = 0.2%
  * 13:45 UTC: Latência = 510ms | Req/s = 1450 | Erros = 0.3%
  * 14:00 UTC: Latência = 780ms | Req/s = 1780 | Erros = 0.8%
  * 14:10 UTC: Latência = 2400ms | Req/s = 2100 | Erros = 4.5%
  * 14:15 UTC: Latência = 5200ms | Req/s = 2400 | Erros = 8.2%
  * 14:20 UTC: Latência = 8100ms | Req/s = 2650 | Erros = 11.7%
- Logs do Pod (chronos-api-79c4d8b9-xk2jp):
  * 14:19:48 [ERROR] [ledger-client] connection pool exhausted (max=20, active=20, waiting=147)
  * 14:19:49 [WARN]  [ledger-client] query timeout after 2000ms: SELECT ... FROM transactions WHERE ...
  * 14:19:49 [ERROR] [handler] POST /v2/transactions/batch failed: context deadline exceeded
  * 14:19:50 [ERROR] [ledger-client] connection reset by peer
  * 14:19:51 [WARN]  [circuit-breaker] ledger-client OPEN (threshold 50%, current 87%)
  * 14:19:52 [ERROR] [reactor] failed to publish message: chronos-api upstream error
- Fila Reactor (chronos-transactions):
  * 50.127 msgs acumuladas, crescendo a ~800/min. Consumer lag atual: 18 min e subindo.
- Estado Geral do Cluster:
  * Chronos: 12/12 pods running (HPA no máximo).
  * Recursos médios: CPU = 62% | Memória = 71%
  * Conexões ativas no banco: 240/250 (limite absoluto do RDS) [21].

# Steps
1. **Correlação Temporal**: Analise a timeline de métricas do Beacon. Identifique o momento exato em que a latência e a taxa de erros começaram a subir exponencialmente.
2. **Cálculo de Saturação de Conexões**: Calcule a demanda máxima que os 12 pods da API podem realizar se cada um tentar usar o limite do pool (`max=20`). Correlacione isso com o limite físico do banco (250) e explique por que temos erros de `connection pool exhausted` e por que as conexões ativas no RDS bateram 240.
3. **Análise de Impacto das Mudanças**: Avalie como as mudanças na v2.48.0 (novo endpoint batch, psycopg 3.2.0, e a redução do timeout de 5s para 2s) atuaram de forma sinérgica para gerar a falha em cascata.
4. **Avaliação de Mitigação**: Compare o tempo de execução, os riscos de downtime e a confiabilidade de duas abordagens:
   - Alternativa 1: Rollback imediato do deploy v2.48.0 -> v2.47.0 via Argo CD.
   - Alternativa 2: Scaling emergencial (aumento manual de limits do RDS e reconfiguração do tamanho do pool).
5. **Recomendação e Ações**: Decida a melhor alternativa e detalhe o plano de ação rápido [22].

# Expectation
Espero um runbook operacional de pós-mortem técnico completo, contendo:
- Diagnóstico técnico detalhado provando a causa raiz por meio de relações matemáticas baseadas no "Input".
- Uma recomendação explícita ("Rollback v2.47.0" ou "Scaling") com avaliação de riscos.
- Comandos `kubectl` e `aws cli` prontos para copiar e colar para executar e validar a mitigação escolhida em menos de 5 minutos.
- Critérios claros de validação de saúde do ambiente após a execução (SLAs esperados para latência e taxa de erro) [23].