# analise-de-riscos-si

Estudo de caso de análise de riscos de segurança da informação aplicado em uma empresa real de varejo de eletrônicos (referenciada como TechRetail), desenvolvido durante a graduação em Segurança da Informação na PUC Minas.

O escopo do projeto cobriu o processo de vendas da empresa, desde o mapeamento de ativos e identificação de vulnerabilidades até a construção de uma matriz de riscos, plano de contingência e plano de continuidade de negócios.

---

## Escopo

- **Empresa:** TechRetail — varejo presencial de eletrônicos, outlet autorizado de fabricante
- **Processo analisado:** Processo de vendas (end-to-end)
- **Metodologia:** Estudo de caso com matriz de risco probabilidade × impacto
- **Referências:** ISO/IEC 27001, LGPD, Marco Civil da Internet

---

## O que foi feito

### 1. Mapeamento de Ativos e Vulnerabilidades

Identificação e classificação de todos os ativos envolvidos no processo de vendas, com mapeamento das ameaças e vulnerabilidades associadas a cada um.

Ativos mapeados: notebooks corporativos, celulares corporativos, sistema ERP, planilhas de estoque, rede Wi-Fi, câmeras de segurança, máquinas de cartão, impressoras fiscais, credenciais de acesso, laboratório técnico e ambiente físico da loja.

→ [Ver mapeamento completo](./mapeamento-de-ativos.md)

### 2. Análise de Shadow IT

Levantamento de tecnologias e dispositivos utilizados pelos colaboradores sem controle ou catalogação pela área de TI, identificados por setor.

Setores analisados: Gestão, Vendas, Atendimento, Marketing, Estoque e Financeiro.

→ [Ver análise de Shadow IT](./shadow-it.md)

### 3. Matriz de Riscos

Avaliação de riscos por meio de matriz probabilidade × impacto, com classificação em quatro níveis de tratamento:

- **A — Ação Imediata / Intolerável**
- **B — Ação Média e Curto Prazo**
- **C — Monitoramento e Gestão**
- **D — Risco Controlável**

Total de riscos mapeados: 40+, cobrindo todos os ativos identificados.

→ [Ver matriz de riscos](./matriz-de-riscos.md)

### 4. Medidas de Contingência

Para cada ativo e ameaça identificados, foram definidos procedimentos de resposta detalhados — incluindo isolamento, recuperação, comunicação e prevenção de reincidência.

→ [Ver medidas de contingência](./contingencia.md)

### 5. Plano de Continuidade de Negócios (BCP)

Definição de parâmetros de continuidade para o processo de vendas, considerado processo crítico da operação.

| Parâmetro | Valor |
|---|---|
| MTD (Tempo Máximo Tolerável de Inatividade) | 4 horas |
| RTO (Tempo Objetivo de Recuperação) | 2 horas |
| RPO (Objetivo de Ponto de Recuperação) | 1 hora |

Cenários críticos cobertos: queda de energia, indisponibilidade do ERP e perda de conectividade.

→ [Ver BCP completo](./bcp.md)

---

## Principais Riscos Identificados

| Ativo | Ameaça | Nível |
|---|---|---|
| Notebooks corporativos | Furto, malware, vazamento de dados | A |
| Sistema ERP | Acesso não autorizado (sem MFA) | A |
| Dados de clientes | Vazamento por acesso irrestrito | A |
| Celulares corporativos | Shadow IT, engenharia social | A |
| Local físico da loja | Invasão, roubo | A |
| Rede da empresa | Acesso não autorizado, criptografia legacy | B |
| Câmeras de segurança | Invasão, indisponibilidade | B |

---

## Aprendizados Técnicos

**Shadow IT é o risco mais subestimado em pequenas empresas.**
Em todos os setores da TechRetail, foram identificados dispositivos e aplicativos em uso sem qualquer controle de TI, celulares pessoais com dados corporativos, apps bancários sem MDM, planilhas armazenadas em contas pessoais. Esse padrão é comum em pequenas e médias empresas brasileiras e representa um vetor de ataque significativo frequentemente ignorado.

**Continuidade de negócios precisa de parâmetros concretos.**
Definir MTD, RTO e RPO força a organização a quantificar o impacto real de uma interrupção. Para uma empresa cujo único processo de receita é a venda presencial, 4 horas de inatividade representa perda direta e mensurável, esse raciocínio muda a prioridade dos investimentos em segurança.

**Risco não é só técnico.**
Boa parte dos riscos críticos identificados envolve pessoas e processos, compartilhamento de credenciais, falta de política de troca de senhas, funcionários suscetíveis a engenharia social. Controles técnicos sem conscientização e treinamento têm eficácia limitada.

---

## Estrutura do Repositório

```
analise-de-riscos-si/
├── README.md
├── mapeamento-de-ativos.md
├── shadow-it.md
├── matriz-de-riscos.md
├── contingencia.md
└── bcp.md
```

---

## Relacionados

- [hybrid-security-lab](https://github.com/l-shiroma/hybrid-security-lab) — Lab de infraestrutura híbrida na AWS com AD, VPN, HTTPS e endpoint security
- [wazuh-soc-lab](https://github.com/l-shiroma/wazuh-soc-lab) — SOC homelab com Wazuh SIEM, Sysmon e mapeamento MITRE ATT&CK
