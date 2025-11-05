# Condições de Teste – API Clínica Veterinária

As Condições de Teste foram definidas com base na análise dos épicos e user stories desenvolvidos para a API Clínica Veterinária.

O objetivo é garantir que todas as funcionalidades implementadas atendam aos critérios de qualidade esperados, assegurando o correto funcionamento dos endpoints de autenticação, autorização e operações clínicas entre médicos veterinários e donos de pets.

**Condição de Teste** é apenas uma ideia geral do que deve ser validado, enquanto o **Plano de Teste** detalha especificamente como implementar cada validação.

---

## 🔐 **Épico 1 – Sistema de Autenticação**

### **User Story 1.1**
Como médico veterinário, quero me registrar no sistema da clínica, para que eu possa acessar e gerenciar informações clínicas dos pacientes.

| ID | Descrição | Prioridade |
|---|---|---|
| **CT01** | Validar registro de médico veterinário com nome, email e senha válidos, deve cadastrar com sucesso. | 🔴 Alta |
| **CT02** | Verificar se o sistema impede registro de médicos duplicados com o mesmo email. | 🔴 Alta |
| **CT03** | Validar se o endpoint retorna status 201 e as informações corretas após o cadastro (sem senha). | 🟡 Média |

### **User Story 1.2**
Como dono de pet, quero me registrar no sistema da clínica, para que eu possa acompanhar os cuidados e histórico do meu animal.

| ID | Descrição | Prioridade |
|---|---|---|
| **CT04** | Validar registro de dono de pet com nome, email e senha válidos, deve cadastrar com sucesso. | 🔴 Alta |
| **CT05** | Verificar se o sistema impede registro de donos duplicados com o mesmo email. | 🔴 Alta |
| **CT06** | Validar se o endpoint retorna status 201 e as informações corretas após o cadastro (sem senha). | 🟡 Média |

### **User Story 1.3**
Como usuário registrado (médico ou dono), quero fazer login no sistema, para que eu possa acessar as funcionalidades disponíveis para meu perfil.

| ID | Descrição | Prioridade |
|---|---|---|
| **CT07** | Validar login de médico veterinário com credenciais corretas retorna token JWT. | 🔴 Alta |
| **CT08** | Validar login de dono de pet com credenciais corretas retorna token JWT. | 🔴 Alta |
| **CT09** | Verificar se login com credenciais inválidas retorna erro de autenticação (status 401). | 🔴 Alta |
| **CT10** | Confirmar se o token JWT contém informações corretas do usuário e role apropriado. | 🟡 Média |

---

## 🛡️ **Épico 2 – Controle de Acesso e Autorização**

### **User Story 2.1**
Como sistema de segurança, quero controlar o acesso aos registros de consultas, para que apenas médicos veterinários possam visualizar informações clínicas.

| ID | Descrição | Prioridade |
|---|---|---|
| **CT11** | Validar que médico autenticado pode acessar listagem de consultas (status 200). | 🔴 Alta |
| **CT12** | Verificar que dono de pet é negado ao tentar acessar consultas (status 403). | 🔴 Alta |
| **CT13** | Validar que requisições sem token de autenticação são rejeitadas (status 401). | 🔴 Alta |
| **CT14** | Verificar que requisições com token inválido são rejeitadas (status 401). | 🟡 Média |

### **User Story 2.2**
Como sistema de segurança, quero controlar o acesso aos registros de procedimentos, para que apenas médicos veterinários possam visualizar informações de procedimentos clínicos.

| ID | Descrição | Prioridade |
|---|---|---|
| **CT15** | Validar que médico autenticado pode acessar listagem de procedimentos (status 200). | 🔴 Alta |
| **CT16** | Verificar que dono de pet é negado ao tentar acessar procedimentos (status 403). | 🔴 Alta |
| **CT17** | Validar proteção adequada dos endpoints de procedimentos contra acesso não autorizado. | 🟡 Média |

### **User Story 2.3**
Como sistema de segurança, quero controlar quem pode cadastrar novos pets, para que apenas médicos veterinários possam registrar animais no sistema.

| ID | Descrição | Prioridade |
|---|---|---|
| **CT18** | Validar que médico autenticado pode criar pets com dados válidos (status 201). | 🔴 Alta |
| **CT19** | Verificar que dono de pet é negado ao tentar criar pets (status 403). | 🔴 Alta |
| **CT20** | Validar que criação de pet sem token de autenticação é rejeitada (status 401). | 🔴 Alta |
| **CT21** | Confirmar que pet é vinculado corretamente ao dono especificado. | 🟡 Média |

---

## 🐾 **Épico 3 – Gestão de Pets**

### **User Story 3.1**
Como médico veterinário, quero visualizar informações de todos os pets da clínica, para que eu possa ter acesso completo aos pacientes para atendimento.

| ID | Descrição | Prioridade |
|---|---|---|
| **CT22** | Validar que médico pode visualizar lista completa de pets da clínica (status 200). | 🔴 Alta |
| **CT23** | Verificar se a resposta contém dados detalhados dos animais cadastrados. | 🟡 Média |
| **CT24** | Confirmar que acesso é adequadamente protegido por autenticação. | 🟡 Média |

### **User Story 3.2**
Como dono de pet, quero visualizar informações dos meus pets, para que eu possa acompanhar os dados dos meus animais.

| ID | Descrição | Prioridade |
|---|---|---|
| **CT25** | Validar que dono pode visualizar apenas seus próprios pets (status 200). | 🔴 Alta |
| **CT26** | Verificar se o sistema filtra automaticamente os pets baseado no usuário logado. | 🔴 Alta |
| **CT27** | Confirmar que acesso é adequadamente protegido por autenticação. | 🟡 Média |

---

## 🏥 **Épico 4 – Operações Clínicas**

### **User Story 4.1**
Como médico veterinário, quero registrar consultas realizadas, para que eu possa manter o histórico médico dos pacientes.

| ID | Descrição | Prioridade |
|---|---|---|
| **CT28** | Validar que médico pode registrar consultas com dados válidos (status 201). | 🔴 Alta |
| **CT29** | Verificar que dono de pet é impedido de registrar consultas (status 403). | 🔴 Alta |
| **CT30** | Validar que operação é adequadamente protegida por autenticação. | 🔴 Alta |
| **CT31** | Confirmar que dados da consulta são armazenados corretamente no sistema. | 🟡 Média |

### **User Story 4.2**
Como médico veterinário, quero registrar procedimentos realizados, para que eu possa documentar todos os tratamentos aplicados.

| ID | Descrição | Prioridade |
|---|---|---|
| **CT32** | Validar que médico pode registrar procedimentos com dados válidos (status 201). | 🔴 Alta |
| **CT33** | Verificar que dono de pet é impedido de registrar procedimentos (status 403). | 🔴 Alta |
| **CT34** | Validar que operação é adequadamente protegida por autenticação. | 🔴 Alta |
| **CT35** | Confirmar que dados do procedimento são armazenados corretamente no sistema. | 🟡 Média |
