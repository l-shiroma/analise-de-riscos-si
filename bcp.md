# Plano de Continuidade de Negócios (BCP)

Definição de parâmetros e estratégias de continuidade para o processo de vendas da TechRetail, identificado como processo crítico da operação por ser a principal — e única — fonte de receita da empresa.

---

## Por que o Processo de Vendas é Crítico

A TechRetail opera exclusivamente de forma presencial. Qualquer interrupção no processo de vendas representa perda direta de receita, impossibilidade de emissão de nota fiscal (risco de autuação fiscal) e perda de controle do estoque em tempo real.

---

## Parâmetros de Continuidade

| Parâmetro | Definição | Valor definido |
|---|---|---|
| MTD (Maximum Tolerable Downtime) | Tempo máximo que o processo pode ficar inativo sem causar dano irreversível ao negócio | 4 horas |
| RTO (Recovery Time Objective) | Tempo máximo para restaurar o processo após uma interrupção | 2 horas |
| RPO (Recovery Point Objective) | Quantidade máxima de dados que pode ser perdida, medida em tempo | 1 hora |

---

## Ativos de Suporte ao Processo

Os seguintes ativos são necessários para que o processo de vendas funcione:

- Sistema ERP (Sankhya)
- Planilhas de estoque (backup offline)
- Impressora fiscal
- Máquina de cartão de crédito
- Celulares corporativos
- Conexão com a internet
- Energia elétrica

---

## Cenários Críticos e Estratégias

### Queda de energia

**Impacto:** Interrupção total do ambiente — ERP, impressoras, máquinas de cartão e iluminação.

**Estratégia de continuidade:**
- No-break para manter equipamentos críticos durante interrupção curta
- Gerador para interrupções prolongadas
- Registro manual de vendas em formulário físico predefinido com posterior lançamento no ERP
- Máquinas de cartão com bateria própria permitem continuar recebendo pagamentos

---

### Indisponibilidade do ERP Sankhya

**Impacto:** Impossibilidade de registrar vendas, consultar estoque e emitir nota fiscal.

**Estratégia de continuidade:**
- Versão offline da base de estoque atualizada diariamente (planilha local)
- Acordo de SLA com fornecedor do ERP definindo tempo máximo de indisponibilidade
- Registro manual de vendas para lançamento retroativo quando o sistema retornar
- Acesso remoto seguro para emissão de notas fiscais a partir de ambiente alternativo

---

### Perda de conectividade com a internet

**Impacto:** Sem acesso ao ERP em nuvem, sem processamento de pagamentos online e sem comunicação externa.

**Estratégia de continuidade:**
- Celulares corporativos com dados móveis como link de backup para acesso ao ERP
- Roteador backup configurado com chip de operadora diferente
- Máquinas de cartão com modo offline para transações de débito

---

## Impactos de uma Interrupção

| Tipo de impacto | Descrição |
|---|---|
| Financeiro | Perda direta de receita por vendas não realizadas |
| Fiscal | Risco de autuação por não emissão de nota fiscal |
| Operacional | Perda de controle de estoque em tempo real |
| Reputacional | Insatisfação de clientes e danos à imagem da empresa |

---

## Recomendações

- Realizar simulações periódicas dos cenários de contingência com a equipe
- Manter formulários físicos de vendas sempre disponíveis e a equipe treinada para usá-los
- Garantir que backups offline do estoque sejam atualizados diariamente de forma automatizada
- Documentar e comunicar os procedimentos de contingência a todos os colaboradores envolvidos no processo de vendas
