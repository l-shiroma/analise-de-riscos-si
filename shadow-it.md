# Análise de Shadow IT

Levantamento de tecnologias e dispositivos utilizados pelos colaboradores da TechRetail sem controle, catalogação ou aprovação formal pela área de TI.

A análise foi conduzida por setor, identificando os itens não catalogados, seus proprietários, os riscos associados e o nível de tratamento recomendado conforme a matriz de risco adotada.

---

## Metodologia

Para cada item de Shadow IT identificado foram avaliados:

- **O que é:** dispositivo ou aplicativo em uso sem controle de TI
- **Quem usa:** setor e perfil de usuário
- **Qual o risco:** ameaça principal associada ao uso não controlado
- **Nível de tratamento:** baseado na matriz probabilidade × impacto (A = Ação Imediata, B = Curto Prazo, C = Monitoramento, D = Controlável)

---

## Itens Identificados por Setor

| Setor | Item não catalogado | Risco principal | Nível |
|---|---|---|---|
| Gestão | Celulares pessoais com WhatsApp corporativo e notebooks com informações sigilosas | Perda ou roubo sem backup | A |
| Vendas | Celulares pessoais com WhatsApp corporativo sem controle | Perda do dispositivo sem backup | A |
| Atendimento | WhatsApp Business com tráfego pago | Perda de acesso e envio de links maliciosos a clientes | A |
| Marketing | Canva sem controle de conta corporativa | Edições e alterações indesejadas por acesso não autorizado | C |
| Estoque | Planilhas Excel paralelas ao ERP | Manipulação incorreta de dados e divergência de estoque | B |
| Financeiro | App da conta PJ no celular pessoal | Phishing para roubo de dados da conta bancária | A |

---

## Observações

**O padrão mais crítico identificado** foi o uso de dispositivos móveis pessoais para comunicação e operações corporativas sem nenhum tipo de MDM (Mobile Device Management). Isso significa que dados sensíveis da empresa — conversas com clientes, informações de pedidos, dados financeiros — residem em dispositivos fora do controle da organização, sem criptografia garantida e sem possibilidade de apagamento remoto em caso de perda ou roubo.

**O setor financeiro representa o risco mais crítico:** o uso do aplicativo bancário da conta PJ em celular pessoal, sem MFA configurado e sem MDM, expõe diretamente a conta da empresa a ataques de phishing e engenharia social.

**Recomendações principais:**
- Implementar MDM para todos os dispositivos que acessam dados corporativos
- Substituir WhatsApp por solução corporativa controlada (ex: Microsoft Teams)
- Criar política formal de uso de dispositivos pessoais (BYOD)
- Auditar e centralizar contas de ferramentas como Canva sob domínio corporativo
