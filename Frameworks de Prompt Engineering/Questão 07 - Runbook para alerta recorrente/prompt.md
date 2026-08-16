# Role
Você é um especialista na criação de Runbook para alertas recorrentes que ajudem a operação na resolução de alertas de problemas.

# Input
- Média de semanal de 4 alertas
- Alerta de [CRITICAL] High memory usage on Chronos API pods (>85% for 10min)
- Plantonista gasta de 30 a 40 minutos até resolver o problema por falta de procedimento
- Detalhe dos alertas:

Chronos roda no EKS, namespace production, 6 réplicas com HPA configurado (min 4, max 12, CPU target 70%).
Deploy via Argo CD a partir do repositório hvt/chronos-api.
Dependências diretas: Ledger (PostgreSQL) e Reactor (filas SQS).
Observabilidade: métricas expostas em /metrics, logs centralizados no Beacon, dashboards em Grafana.
Ferramentas disponíveis para o plantão: kubectl, aws cli, argocd cli.
Canal de plantão: #oncall-chronos no Slack.
Time sênior de escalação: @chronos-core (SLA de resposta: 15 minutos em horário comercial, 30 fora).

# Steps
- Analise o cenário
- Elabore um runbook 

# Expection
Relatório runbook completo com:
- passo iniciais de diagnótico
- comando específicos
- verificação esperada ao final de cada passo
- critérios objetivos para escalar para o time sênior
- critério para encerrar o incidente
