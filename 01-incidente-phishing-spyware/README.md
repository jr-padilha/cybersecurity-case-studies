# 🛡️ Estudo de Caso: Incidente de Phishing, Spyware e Plano de Mitigação

Análise de incidente e proposta de melhoria contínua desenvolvida na disciplina de **Cibersegurança** (CST em Segurança Cibernética — UniCesumar).

---

## 📋 1. Resumo do Incidente
* **Ativos Impactados:** Credenciais de acesso corporativas e informações confidenciais de clientes e colaboradores.
* **Ameaça:** Ataque de *phishing* por e-mail fraudulento, resultando na execução e instalação bem-sucedida de um *spyware*.
* **Risco:** Quebra de confidencialidade de dados da empresa, com potencial para danos reputacionais, prejuízos operacionais e sanções regulamentares.

---

## 🔍 2. Vulnerabilidades Identificadas
* **Vulnerabilidade Técnica:** Ausência de atualização no antivírus, reduzindo a eficácia na detecção da ameaça.
* **Vulnerabilidade Humana:** Falta de capacitação para identificar o e-mail malicioso e sinais de fraude.

---

## 🛠️ 3. Plano de Melhoria Contínua

| Contramedida | Descrição Técnica | Classificação | Objetivo Principal |
| :--- | :--- | :--- | :--- |
| **Gestão de Atualizações** | Política automatizada de atualização diária das definições e softwares de proteção | Detecção | Reduzir a janela de exposição e acelerar a detecção de ameaças |
| **Treinamento de Funcionários** | Capacitação teórica e simulações práticas com cenários reais de ameaças | Prevenção | Reduzir falhas humanas no reconhecimento de e-mails suspeitos |
| **Firewall de DNS** | Filtragem de consultas DNS para bloquear links/domínios maliciosos antes da resolução | Prevenção | Impedir comunicação com endereços suspeitos e evitar o download de *malware* |

---

## 📚 Referências
* CAVALCANTE, Italo Gervásio. *Cibersegurança*. Indaial, SC: Arqué, 2023.
* FORTINET. *O que é um firewall DNS?* [S. l.], 2026. Disponível em: <https://www.fortinet.com/br/resources/cyberglossary/dns-firewall>. Acesso em: 22 out. 2026.
