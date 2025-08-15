# ☁️ Relatório de Implementação de Serviços AWS

**📅 Data:** 15/08/2025  
**🏢 Empresa:** Abstergo Industries  
**👩‍💻 Responsável:** Thayna Queiroz  

---

## 📖 Introdução

Este documento apresenta o processo de implementação inicial de serviços da **AWS** na **Abstergo Industries**, realizado por **Thaynã Queiroz**.

A empresa, que até então utilizava apenas infraestrutura **on-premises**, buscava soluções para:

- 📉 Reduzir custos operacionais  
- ⚡ Melhorar a disponibilidade de sistemas  
- 🚀 Modernizar a arquitetura de TI  

O projeto concentrou-se em três serviços essenciais: **Amazon EC2**, **Amazon S3** e **Amazon RDS**.

---

## 🛠️ Descrição do Projeto

O projeto foi dividido em **três etapas**, cada uma com foco na substituição de componentes críticos da infraestrutura local por soluções em nuvem, garantindo **economia**, **escalabilidade** e **simplicidade de manutenção**.

---

### **Etapa 1 — Computação em Nuvem**
**💻 Serviço:** [Amazon EC2](https://aws.amazon.com/pt/ec2/)  
**🎯 Objetivo:** Substituir servidores físicos por servidores virtuais escaláveis  

**📌 Caso de uso:**
- Servidores locais para aplicações internas geravam custos com energia, refrigeração e manutenção.  
- Migração para instâncias otimizadas para custo (**t4g.small** com **Amazon Linux**).  
- Implementação de **agendamento de desligamento automático** fora do horário comercial para economia extra.  

---

### **Etapa 2 — Armazenamento Escalável e Seguro**
**🗄️ Serviço:** [Amazon S3](https://aws.amazon.com/pt/s3/)  
**🎯 Objetivo:** Centralizar e proteger arquivos corporativos  

**📌 Caso de uso:**
- Arquivos e backups antes armazenados em servidores locais (sujeitos a falhas e limitações).  
- Migração para o **Amazon S3**, garantindo **alta durabilidade** e **acesso controlado**.  
- Configuração de **políticas de ciclo de vida** para arquivamento automático em **S3 Glacier Instant Retrieval**.  

---

### **Etapa 3 — Banco de Dados Gerenciado**
**🗃️ Serviço:** [Amazon RDS](https://aws.amazon.com/pt/rds/)  
**🎯 Objetivo:** Garantir alta disponibilidade e segurança dos bancos de dados  

**📌 Caso de uso:**
- Bancos de dados locais exigiam manutenção manual e apresentavam risco de falhas.  
- Migração para o **Amazon RDS** com:
  - **Multi-AZ**
  - **Backups automáticos**
  - **Escalabilidade vertical sob demanda**
- Redução de custos com licenciamento e menor carga de trabalho para a equipe de TI.  

---

## ✅ Conclusão

A implementação dos serviços **EC2**, **S3** e **RDS** trouxe para a **Abstergo Industries**:

- 💰 **Redução de custos** com infraestrutura física  
- 🔒 **Mais segurança** e durabilidade no armazenamento  
- ⚡ **Maior confiabilidade** dos bancos de dados críticos  

**📌 Próximos passos sugeridos:**
- Monitoramento com **Amazon CloudWatch**  
- Backup e recuperação de dados com **AWS Backup**  
- Controle de acesso via **IAM**  
- Automação de tarefas com **AWS Lambda**  

---

## 📎 Anexos

- 🔗 [Amazon EC2](https://aws.amazon.com/pt/ec2/)  
- 🔗 [Amazon S3](https://aws.amazon.com/pt/s3/)  
- 🔗 [Amazon RDS](https://aws.amazon.com/pt/rds/)  

---

**✍️ Assinatura:** 
Thaynã Queiroz

