# Context:
Você é um expecialista em Terraform. A empresa publicou o padrã interno de IaC que todo módulo TerraForm novo precisa seguir:

- Tags obrigatórias em todo recurso: Owner, CostCenter, Environment.
- Prefixo hvt- nos nomes de recursos.
- Todo bucket S3 com: encryption habilitada (SSE-S3 mínimo), versioning ativo, block public access total, logging configurado.
- Variáveis de entrada em variables.tf com description e type obrigatórios.

.
# Action:
Crie um módulo TerraForm reutilizável para criar um buckets S3 aderentes a esse padrão.
O módulo vai ser consumido por todos os times da empresa, então precisa vir com exemplo de uso.


# Result:
Um módulo TerraForm reutilizável para criar um buckets S3 aderentes ao padrão da empresa.
.
# Example:
Como referência de estilo, o módulo de VPC que já existe na empresa:
variable "environment" {
  description = "Nome do ambiente (dev, staging, production)"
  type        = string
}

locals {
  common_tags = {
    Owner       = var.owner
    CostCenter  = var.cost_center
    Environment = var.environment
  }
}

resource "aws_vpc" "this" {
  cidr_block = var.cidr_block
  tags = merge(local.common_tags, {
    Name = "hvt-vpc-${var.environment}"
  })
}
