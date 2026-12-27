# 💈 BarberSuaVibe | Sistema de Gestão para Barbearia

Projeto Integrador desenvolvido no **Senac** com o objetivo de modernizar e organizar o controle de atendimentos, serviços, clientes e pagamentos de uma barbearia.

---

## 🎯 Objetivo do Projeto
Substituir controles manuais por um sistema estruturado com banco de dados relacional, garantindo agilidade no agendamento de serviços, histórico preciso de clientes e controle financeiro por atendimento.

---

## 🛠️ Tecnologias Utilizadas
* **Banco de Dados:** MySQL (Modelagem Relacional DER + Scripts DDL/DML)
* **Back-end / Aplicação:** Java & SQL
* **Ferramentas:** MySQL Workbench, Git & GitHub

---

## 🗄️ Modelagem do Banco de Dados (DER)
A estrutura relacional conta com 4 entidades principais (`Cliente`, `Servico`, `Atendimento` e `Pagamento`), aplicando cardinalidades **1:N** e **1:1** para garantir a integridade referencial dos atendimentos e pagamentos:

![Diagrama Entidade-Relacionamento BarberSuaVibe](./docs/02-diagrama-der-barbersuavibe.png)

---

## 📌 Progresso do Projeto
- [x] **Etapa 1:** Levantamento de Requisitos e Documentação do Projeto ([`docs/`](./docs))
- [x] **Etapa 2:** Modelagem do Banco de Dados — Diagrama Entidade-Relacionamento ([`DER`](./docs/02-diagrama-der-barbersuavibe.png))

---

## 📄 Documentação e Modelos
Os documentos de especificação e o arquivo original do MySQL Workbench (`.mwb`) estão disponíveis na pasta [`/docs`](./docs).

---
Desenvolvido por **Carregosa Tech** | Projeto Integrador Senac
