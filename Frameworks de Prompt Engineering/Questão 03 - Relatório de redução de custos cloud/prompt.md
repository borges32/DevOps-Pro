# Task
Analise nossa infraestrutura atual da AWS para identificar oportunidades de otimiza

# Action
Examine os dados da infraestrura no CVS abaixo e faça:
1. Análise da infraestrutura atual
2. Consulte a internet e verifique o recursos disponíveis e seus valores
3. Proponha ajuste para redução do custo com serviçõs cloud de 15% no próximos 3 meses sem degradar o SLA.

CSV

servico,categoria,custo_mensal_usd,uso_medio_pct,observacao
EC2 reservada,compute,4200,72,contrato de 1 ano
EC2 on-demand,compute,8200,45,workloads variaveis
EKS,compute,6700,58,3 clusters
RDS PostgreSQL,databases,8200,62,multi-AZ
ElastiCache Redis,databases,2100,40,cluster de producao
S3 Standard,storage,3100,,5 buckets principais
EBS gp3,storage,1600,68,volumes de producao
CloudWatch Logs,observability,2800,,retencao de 90 dias
CloudWatch Metrics,observability,900,,
Data Transfer Out,network,1900,,trafego entre regioes
NAT Gateway,network,1200,,3 gateways ativos
Lambda,compute,900,30,~12M invocacoes/mes

# Goal
O objetivo final é reduzir nossa fatura mensal da AWS nos próxumo 3 mesess em 15% sem degradação do SLA.