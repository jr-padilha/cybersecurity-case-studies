# 🛡️ Estudo de Caso: Incidente de Ransomware, Dupla Extorsão e Resposta a Incidentes

Análise de impacto, contramedidas preventivas e ações corretivas desenvolvida na disciplina de **Cibersegurança** (CST em Segurança Cibernética — UniCesumar).

---

## 🔐 1. Impacto na Tríade CID (Confidencialidade, Integridade e Disponibilidade)
* **Confidencialidade:** Exfiltração prévia de dados e informações sigilosas de clientes antes da criptografia, configurando cenário de dupla extorsão com ameaça de vazamento em 48 horas caso não haja pagamento.
* **Integridade:** Alteração não autorizada dos arquivos por criptografia maliciosa, comprometendo a confiabilidade dos dados originais — sem garantia de entrega íntegra mesmo mediante pagamento de resgate.
* **Disponibilidade:** Perda de acesso autorizado por parte dos colaboradores, interrompendo a operação da empresa.

---

## 🛡️ 2. Contramedidas Preventivas
* **Backup com Regra 3-2-1:** Manutenção de 3 cópias dos dados, em 2 mídias distintas (ex.: local e nuvem), com pelo menos 1 cópia offline ou imutável e 1 cópia geograficamente isolada, aliada a automação e testes periódicos de restauração.
* **Gestão de Patches e Proteção de Endpoint/Rede:** Aplicação contínua de atualizações de segurança em sistemas e programas para eliminar brechas exploráveis, reforçada por antivírus, EDR e firewall.

---

## 🚑 3. Contramedidas Corretivas e Resposta ao Incidente
* **Contenção e Erradicação:** Isolamento imediato dos sistemas afetados da rede, contenção da ameaça e validação de backups íntegros para restauração.
* **Recuperação e Preservação de Evidências:** Quando o backup também é afetado, buscar *decryptors* legítimos e preservar cópias dos arquivos criptografados e da nota de resgate (considerando avanços futuros, apreensões ou falhas criptográficas), evitando o pagamento de resgate como primeira opção.
* **Conformidade e Comunicação:** Como o caso envolve dados pessoais de clientes, notificar a ANPD e acionar órgãos responsáveis por segurança digital.

---

## 📚 Referências
* MORGADO, Júlia F. *What is the 3-2-1 Backup Rule?* Publicado em 5 fev. 2024. Atualizado em 3 jul. 2026. Disponível em: <https://www.veeam.com/blog/321-backup-rule.html>. Acesso em: 18 out. 2026.
