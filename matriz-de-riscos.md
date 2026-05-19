# Matriz de Riscos

Avaliação de riscos por meio de matriz probabilidade × impacto, aplicada a todos os ativos mapeados no processo de vendas da TechRetail.

---

## Metodologia

Cada risco foi avaliado em duas dimensões:

- **Probabilidade:** escala de 1 a 5 (1 = muito baixa, 5 = muito alta)
- **Impacto:** escala de 1 a 5 (1 = insignificante, 5 = catastrófico)

O nível de risco resultante determina o tratamento necessário:

| Nível | Descrição |
|---|---|
| **A** | Ação Imediata — Intolerável |
| **B** | Ação Média e Curto Prazo |
| **C** | Monitoramento e Gestão |
| **D** | Risco Controlável |

---

## Matriz Completa

| Ativo | Ameaça | Vulnerabilidade | Probabilidade | Impacto | Nível |
|---|---|---|---|---|---|
| Notebooks corporativos | Furto | Uso sem monitoramento | 4 | 5 | A |
| Notebooks corporativos | Malware | Falta de criptografia | 4 | 3 | A |
| Notebooks corporativos | Vazamento de dados | Falta de criptografia | 4 | 5 | A |
| Notebooks corporativos | Acesso não autorizado | Senhas fracas | 4 | 5 | A |
| Notebooks corporativos | Engenharia social | Falta de conscientização | 4 | 5 | A |
| Celulares corporativos | Vazamento de dados | Shadow IT | 3 | 5 | A |
| Celulares corporativos | Vazamento de dados | Falta de criptografia | 4 | 5 | A |
| Celulares corporativos | Acesso não autorizado | Senhas fracas | 3 | 5 | A |
| Celulares corporativos | Acesso não autorizado | Ausência de MFA | 2 | 5 | A |
| Celulares corporativos | Engenharia social | Smishing | 3 | 5 | A |
| Celulares corporativos | Engenharia social | Vishing | 2 | 5 | A |
| Planilhas de estoque | Perda de acesso | Ausência de backup | 3 | 3 | B |
| Planilhas de estoque | Vazamento de dados | Armazenamento em contas pessoais | 3 | 4 | A |
| Sistema ERP (Sankhya) | Acesso não autorizado | Ausência de MFA | 4 | 5 | A |
| Sistema ERP (Sankhya) | Acesso não autorizado | Acesso não monitorado | 3 | 5 | A |
| Sistema ERP (Sankhya) | Alteração de dados | Acesso não monitorado | 3 | 3 | A |
| Produtos vendidos | Furto | Estoque sem monitoramento | 4 | 5 | A |
| Produtos vendidos | Furto | Controle de acesso físico frágil | 3 | 5 | A |
| Produtos vendidos | Extravio | Estoque sem monitoramento | 3 | 3 | B |
| Rede da empresa | Acesso não autorizado | Configuração fraca | 3 | 3 | B |
| Rede da empresa | Acesso não autorizado | Criptografia legacy | 2 | 3 | B |
| Rede da empresa | Acesso não autorizado | Falhas no isolamento | 1 | 3 | C |
| Dados de clientes | Vazamento de dados | Armazenamento inseguro | 3 | 5 | A |
| Dados de clientes | Vazamento de dados | Acesso irrestrito | 4 | 5 | A |
| Dados de clientes | Roubo de identidade | Acesso irrestrito | 3 | 4 | A |
| Dados de clientes | Engenharia social | Funcionários manipulados | 3 | 5 | A |
| Câmeras de segurança | Invasão | Sem autenticação forte | 3 | 3 | B |
| Câmeras de segurança | Invasão | Câmeras IP desprotegidas | 3 | 3 | B |
| Câmeras de segurança | Indisponibilidade | Câmeras IP desprotegidas | 3 | 3 | B |
| Máquina de cartão | Captura de dados | Sem verificação física regular | 1 | 5 | B |
| Máquina de cartão | Captura de dados | Firmware desatualizado | 1 | 5 | B |
| Impressora fiscal | Impressão indevida | Sem controle de acesso em rede | 1 | 3 | C |
| Local físico da loja | Invasão | Acesso físico desprotegido | 3 | 5 | A |
| Local físico da loja | Invasão | Portas sem controle | 3 | 5 | A |
| Local físico da loja | Roubo | Acesso físico desprotegido | 4 | 5 | A |
| Local físico da loja | Vandalismo | Acesso físico desprotegido | 2 | 5 | A |
| Contas no ERP | Acesso não autorizado | Controle de acesso ineficaz | 3 | 5 | A |
| Contas no ERP | Acesso não autorizado | Compartilhamento de contas | 3 | 3 | B |
| Contas no ERP | Abuso de privilégios | Controle de acesso ineficaz | 2 | 4 | B |
| Credenciais (PINs) | Acesso não autorizado | PINs compartilhados | 2 | 5 | A |
| Credenciais (PINs) | Acesso não autorizado | Ausência de política de troca | 1 | 5 | B |
| Credenciais (PINs) | Engenharia social | Funcionários enganados | 2 | 4 | B |
| Laboratório técnico | Vazamento de dados | Controle de acesso frágil | 2 | 4 | B |
| Laboratório técnico | Furto de aparelhos | Equipamentos não protegidos | 3 | 5 | A |
| Sistema de alarme | Desativação intencional | Dependência de terceiros | 1 | 5 | B |
| Sistema de alarme | Interrupção de serviço | Sem criptografia nas comunicações | 3 | 3 | B |
| Sistema de alarme | Roubo de informações | Credenciais fracas ou compartilhadas | 3 | 5 | A |

---

## Resumo por Nível de Risco

| Nível | Quantidade | Tratamento |
|---|---|---|
| A — Intolerável | 28 | Ação imediata |
| B — Curto Prazo | 15 | Ação média e curto prazo |
| C — Monitoramento | 2 | Monitoramento e gestão |
| D — Controlável | 0 | — |

---

## Principais Conclusões

**28 riscos classificados como nível A (intolerável)** — a maioria concentrada em dispositivos corporativos, dados de clientes, sistema ERP e ambiente físico da loja.

**O sistema ERP sem MFA** é o risco mais crítico do ponto de vista de negócio — um acesso não autorizado ao Sankhya comprometeria dados financeiros, cadastro de clientes e controle de estoque simultaneamente.

**Dispositivos móveis** representam o vetor de ataque mais amplo — presentes em todos os setores, sem MDM, com dados corporativos sensíveis e sem possibilidade de apagamento remoto.
