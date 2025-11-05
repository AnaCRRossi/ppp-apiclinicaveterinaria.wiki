# 🩺 API Clínica Veterinária

Bem-vindo à documentação do projeto **API Clínica Veterinária**!  

Esta API foi desenvolvida com o objetivo de oferecer uma **solução simples, organizada e eficiente** para a **gestão de clínicas veterinárias**, permitindo o controle de **médicos, donos de pets, pacientes e registros clínicos**.  

A proposta é fornecer uma base sólida para estudos e demonstrações de **boas práticas em testes de software e qualidade (QA)**, utilizando ferramentas modernas e amplamente adotadas pelo mercado.

---

## 🎯 Objetivo do Projeto

A **API Clínica Veterinária** visa centralizar o gerenciamento das operações básicas de uma clínica, proporcionando:

- **Sistema de autenticação completo** com roles diferenciados (médico/dono);  
- **Cadastro e gerenciamento de médicos veterinários** com controle de acesso total;  
- **Cadastro de pacientes (pets)** e vinculação com seus respectivos donos;  
- **Registro e acompanhamento de consultas realizadas** pelos médicos;  
- **Registro de procedimentos clínicos** executados nos pacientes;  
- **Controle de acesso baseado em permissões**, garantindo que donos vejam apenas seus pets e médicos tenham acesso completo;  
- **Histórico completo dos pacientes** com consultas e procedimentos registrados.

O sistema foi construído pensando em escalabilidade, organização e testabilidade, com foco na qualidade e no aprendizado de práticas modernas de QA.

---

## 🧩 Tecnologias Utilizadas

A API foi desenvolvida utilizando as seguintes tecnologias:

### **🔧 Backend & Infraestrutura**
- **Node.js** – Ambiente de execução JavaScript no servidor;  
- **Express.js** – Framework para criação e gerenciamento de rotas RESTful;  
- **JWT (JSON Web Tokens)** – Autenticação stateless e controle de sessões;  

### **📚 Documentação**
- **Swagger/OpenAPI 3.0** – Documentação interativa e completa da API;  
- **YAML** – Formato de configuração da documentação.

### **🧪 Testes & Qualidade**
- **Mocha** – Framework de testes JavaScript;  
- **Chai** – Biblioteca de asserção para testes funcionais;  
- **SuperTest** – Cliente HTTP para testes de integração da API;  
- **K6** – Ferramenta de testes de performance e carga.

---

## 🧪 Testes e Qualidade

O projeto contempla uma **suíte completa de testes automatizados**, com o objetivo de garantir o correto funcionamento, qualidade e desempenho da aplicação:

### **🔍 Testes Funcionais Implementados**
- **Framework:** Mocha + Chai + SuperTest para testes de integração;  
- **Cobertura:** 22 testes automatizados abrangendo autenticação e autorização;  
- **Taxa de Sucesso:** 91% de aprovação (20 testes passando, 2 bugs identificados);  
- **Organização:** Estrutura modular com helpers, fixtures e utilitários reutilizáveis;  
- **Isolamento:** Limpeza automática do banco entre testes para garantir independência.

### **🔐 Testes de Autenticação**
- Registro e login de médicos e donos;  
- Validação de tokens JWT;  
- Detecção de emails duplicados;  
- Verificação de credenciais válidas e inválidas.

### **🛡️ Testes de Autorização**
- Controle de acesso por perfil (médico vs dono);  
- Proteção de endpoints sem token;  
- Validação de permissões específicas por recurso;  
- Verificação de tokens inválidos ou expirados.

### **📊 Testes de Performance**
- **Ferramenta:** K6 para avaliação de carga e performance;  
- **Cenários:** Teste de endpoints sob diferentes níveis de uso;  
- **Dashboards:** Relatórios em tempo real com métricas detalhadas.

### **✅ Boas Práticas de QA**
- **Estrutura organizada:** Pastas bem definidas e nomenclatura clara;  
- **Versionamento:** Controle no GitHub com branches específicas;  
- **Documentação viva:** Testes servem como especificação dos requisitos;  
- **Rastreabilidade:** Mapeamento completo de épicos para cenários de teste;  
- **Manutenção contínua:** Helpers reutilizáveis e dados padronizados.

---


