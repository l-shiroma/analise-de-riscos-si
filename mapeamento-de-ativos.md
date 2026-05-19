# Mapeamento de Ativos e Vulnerabilidades

Identificação e classificação de todos os ativos envolvidos no processo de vendas da TechRetail, com mapeamento das ameaças e vulnerabilidades associadas a cada um.

---

## Metodologia

Para cada ativo foram identificados:
- **Tipo de segurança:** Lógica, Física ou ambas
- **Ameaças:** eventos de segurança que podem afetar o ativo
- **Vulnerabilidades:** fraquezas que tornam o ativo suscetível às ameaças

---

## Componentes e Eventos de Segurança

| Componente | Tipo | Eventos de Segurança |
|---|---|---|
| Notebooks dos vendedores | Lógica/Informação | Malware, roubo de informações, adulteração de dados |
| Sistema ERP (Sankhya) | Lógica | Brute force, falha de disponibilidade |
| Máquina de cartão | Física/Lógica | Clonagem de cartão, interceptação de dados em trânsito |
| Impressora de notas fiscais | Física/Informação | Exposição de informação sensível, impressão indevida |
| Wi-Fi público | Lógica | Man-in-the-Middle, rogue access points, malware |
| Câmeras de segurança | Física/Lógica | Acesso não autorizado, DoS, interceptação de vídeo |
| Credenciais de usuários | Lógica | Engenharia social, phishing |
| Ambiente físico | Física | Acesso não autorizado, furto, vandalismo |

---

## Mapeamento Detalhado de Ameaças e Vulnerabilidades

| Ativo | Ameaça | Vulnerabilidade |
|---|---|---|
| Notebooks corporativos | Furto | Uso sem monitoramento |
| Notebooks corporativos | Malware | Falta de criptografia nos dados |
| Notebooks corporativos | Vazamento de dados | Falta de criptografia nos dados |
| Notebooks corporativos | Acesso não autorizado | Senhas fracas |
| Notebooks corporativos | Engenharia social | Falta de conscientização sobre phishing |
| Celulares corporativos | Vazamento de dados | Uso de apps Shadow IT |
| Celulares corporativos | Vazamento de dados | Falta de criptografia nos dados |
| Celulares corporativos | Acesso não autorizado | Senhas fracas |
| Celulares corporativos | Acesso não autorizado | Ausência de MFA |
| Celulares corporativos | Engenharia social | Smishing |
| Celulares corporativos | Engenharia social | Vishing |
| Planilhas de controle de estoque | Perda de acesso | Ausência de backup |
| Planilhas de controle de estoque | Vazamento de dados | Armazenamento em contas pessoais |
| Sistema ERP (Sankhya) | Acesso não autorizado | Ausência de MFA |
| Sistema ERP (Sankhya) | Acesso não autorizado | Acesso não monitorado |
| Sistema ERP (Sankhya) | Alteração de dados | Acesso não monitorado |
| Produtos vendidos | Furto | Estoque sem monitoramento |
| Produtos vendidos | Furto | Controle de acesso físico frágil |
| Produtos vendidos | Extravio | Estoque sem monitoramento |
| Rede da empresa | Acesso não autorizado | Configuração fraca |
| Rede da empresa | Acesso não autorizado | Criptografia legacy |
| Rede da empresa | Acesso não autorizado | Falhas no isolamento entre redes |
| Dados de clientes | Vazamento de dados | Armazenamento inseguro |
| Dados de clientes | Vazamento de dados | Acesso irrestrito |
| Dados de clientes | Roubo de identidade | Acesso irrestrito |
| Dados de clientes | Engenharia social | Funcionários manipulados a fornecer dados |
| Câmeras de segurança | Invasão | Acesso remoto sem autenticação forte |
| Câmeras de segurança | Invasão | Câmeras IP desprotegidas |
| Câmeras de segurança | Indisponibilidade | Câmeras IP desprotegidas |
| Máquina de cartão | Captura de dados de pagamento | Falta de verificação física regular |
| Máquina de cartão | Captura de dados de pagamento | Firmware desatualizado |
| Impressora de notas fiscais | Impressão indevida | Conexão em rede sem controle de acesso |
| Local físico da loja | Invasão | Acesso físico desprotegido |
| Local físico da loja | Invasão | Portas sem controle |
| Local físico da loja | Roubo | Acesso físico desprotegido |
| Local físico da loja | Vandalismo | Acesso físico desprotegido |
| Contas no ERP | Acesso não autorizado | Controle de acesso ineficaz |
| Contas no ERP | Acesso não autorizado | Compartilhamento de contas |
| Contas no ERP | Abuso de privilégios | Controle de acesso ineficaz |
| Credenciais (PINs) | Acesso não autorizado | PINs compartilhados |
| Credenciais (PINs) | Acesso não autorizado | Ausência de política de troca |
| Credenciais (PINs) | Engenharia social | Funcionários enganados a fornecer credenciais |
| Laboratório técnico | Vazamento de dados | Controle de acesso frágil |
| Laboratório técnico | Furto de aparelhos | Equipamentos não protegidos |
| Sistema de alarme terceirizado | Desativação intencional | Dependência de terceiros |
| Sistema de alarme terceirizado | Interrupção de serviço | Falta de criptografia nas comunicações |
| Sistema de alarme terceirizado | Roubo de informações | Credenciais fracas ou compartilhadas |
