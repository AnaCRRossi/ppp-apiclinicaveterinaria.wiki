# 🧪 Plano e Estratégia de Testes Adaptada

**Projeto**: API Clínica Veterinária  
**Versão**: 1.0  
**Data**: Novembro 2025  

---

## 1. Épicos e Estimativa Geral de Esforço em Testes

| Épico | Esforço |
|-------|---------|
| Sistema de Autenticação | Alto |
| Controle de Acesso e Autorização | Médio |
| Gestão de Pets | Médio |
| Operações Clínicas | Médio |
| Infraestrutura de Testes | Alto |

---

## 2. User Stories e Estimativa de Esforço em Testes

### **🔐 Épico 1: Sistema de Autenticação**

| Código | Descrição | Esforço |
|--------|-----------|---------|
| **US1.1** | Como médico veterinário quero me registrar no sistema prestador da clínica para acessar o sistema. | Alto |
| **US1.2** | Como dono de pet quero me registrar no sistema para acessar funcionalidades disponíveis. | Alto |
| **US1.3** | Como usuário registrado quero fazer login para acessar minha conta autenticada. | Alto |

### **🛡️ Épico 2: Controle de Acesso e Autorização**

| Código | Descrição | Esforço |
|--------|-----------|---------|
| **US2.1** | Como sistema quero controlar acesso a consultas para disponibilizar apenas para médicos. | Alto |
| **US2.2** | Como sistema quero controlar acesso a procedimentos para disponibilizar apenas para médicos. | Alto |
| **US2.3** | Como sistema quero controlar criação de pets para permitir apenas médicos autenticados. | Médio |

### **🐾 Épico 3: Gestão de Pets**

| Código | Descrição | Esforço |
|--------|-----------|---------|
| **US3.1** | Como médico quero visualizar todos os pets da clínica para ter acesso completo aos pacientes. | Alto |
| **US3.2** | Como dono quero visualizar apenas meus pets para acompanhar meus animais. | Médio |

### **🏥 Épico 4: Operações Clínicas**

| Código | Descrição | Esforço |
|--------|-----------|---------|
| **US4.1** | Como médico quero registrar consultas realizadas para manter histórico médico dos pacientes. | Alto |
| **US4.2** | Como médico quero registrar procedimentos realizados para documentar tratamentos aplicados. | Alto |

### **🧪 Épico 5: Infraestrutura de Testes**

| Código | Descrição | Esforço |
|--------|-----------|---------|
| **US5.1** | Como QA quero implementar testes automatizados com framework robusto para garantir qualidade. | Alto |
| **US5.2** | Como QA quero criar helpers reutilizáveis para facilitar manutenção dos testes. | Médio |

---

## 3. Condições de Teste e Cenários

### **CT 1.1 - Como médico veterinário quero me registrar no sistema prestador da clínica para acessar o sistema.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Cadastrar médico com nome, email e senha válidos | **POST /auth/medico/register** - Cadastro realizado com sucesso | Alto |
| C02 | Tentar cadastrar médico com email já existente | **POST /auth/medico/register** - Erro 400 com mensagem apropriada | Alto |
| C03 | Validar formato da resposta após cadastro | **POST /auth/medico/register** - Respsta com id, nome, email (sem senha) | Alto |

### **CT 1.2 - Como dono de pet quero me registrar no sistema para acessar funcionalidades disponíveis.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Cadastrar dono com nome, email e senha válidos | **POST /auth/dono/register** - Cadastro realizado com sucesso | Alto |
| C02 | Tentar cadastrar dono com email já existente | **POST /auth/dono/register** - Erro 400 com mensagem apropriada | Alto |
| C03 | Validar formato da resposta após cadastro | **POST /auth/dono/register** - Resposta com id, nome, email (sem senha) | Alto |

### **CT 1.3 - Como usuário registrado quero fazer login para acessar minha conta autenticada.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Fazer login com credenciais de médico válidas | **POST /auth/login** - Login realizado, token JWT retornado | Alto |
| C02 | Fazer login com credenciais de dono válidas | **POST /auth/login** - Login realizado, token JWT retornado | Alto |
| C03 | Tentar login com credenciais inválidas | **POST /auth/login** - Erro 401 com mensagem de credenciais inválidas | Alto |
| C04 | Validar conteúdo do token JWT retornado | **POST /auth/login** - Token contém role correto (medico/dono) | Médio |

### **CT 2.1 - Como sistema quero controlar acesso a consultas para disponibilizar apenas para médicos.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Médico autenticado acessa listagem de consultas | **GET /consultas** - Acesso permitido, lista retornada | Alto |
| C02 | Dono autenticado tenta acessar consultas | **GET /consultas** - Acesso negado com erro 403 | Alto |
| C03 | Requisição sem token de autenticação | **GET /consultas** - Erro 401, token não fornecido | Alto |
| C04 | Requisição com token inválido | **GET /consultas** - Erro 401, token inválido | Médio |

### **CT 2.2 - Como sistema quero controlar acesso a procedimentos para disponibilizar apenas para médicos.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Médico autenticado acessa listagem de procedimentos | **GET /procedimentos** - Acesso permitido, lista retornada | Alto |
| C02 | Dono autenticado tenta acessar procedimentos | **GET /procedimentos** - Acesso negado com erro 403 | Alto |
| C03 | Requisição sem token de autenticação | **GET /procedimentos** - Erro 401, token não fornecido | Alto |
| C04 | Requisição com token inválido | **GET /procedimentos** - Erro 401, token inválido | Médio |

### **CT 2.3 - Como sistema quero controlar criação de pets para permitir apenas médicos autenticados.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Médico autenticado cria pet com dados válidos | **POST /pets** - Pet criado com sucesso, status 201 | Alto |
| C02 | Dono autenticado tenta criar pet | **POST /pets** - Acesso negado com erro 403 | Alto |
| C03 | Requisição sem token de autenticação | **POST /pets** - Erro 401, token não fornecido | Alto |
| C04 | Validar vinculação do pet ao dono | **POST /pets** - Pet associado corretamente ao donoId informado | Médio |

### **CT 3.1 - Como médico quero visualizar todos os pets da clínica para ter acesso completo aos pacientes.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Médico autenticado busca lista de pets | **GET /pets** - Lista completa de pets retornada | Alto |
| C02 | Validar dados detalhados dos pets | **GET /pets** - Resposta contém informações completas | Médio |
| C03 | Verificar proteção por autenticação | **GET /pets** - Endpoint protegido adequadamente | Médio |

### **CT 3.2 - Como dono quero visualizar apenas meus pets para acompanhar meus animais.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Dono autenticado busca seus pets | **GET /pets** - Apenas pets do próprio dono retornados | Alto |
| C02 | Validar filtragem automática por usuário | **GET /pets** - Sistema filtra automaticamente por donoId | Alto |
| C03 | Verificar proteção por autenticação | **GET /pets** - Endpoint protegido adequadamente | Médio |

### **CT 4.1 - Como médico quero registrar consultas realizadas para manter histórico médico dos pacientes.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Médico autenticado registra consulta válida | **POST /consultas** - Consulta criada com sucesso, status 201 | Alto |
| C02 | Dono autenticado tenta registrar consulta | **POST /consultas** - Acesso negado com erro 403 | Alto |
| C03 | Requisição sem token de autenticação | **POST /consultas** - Erro 401, token não fornecido | Alto |
| C04 | Validar armazenamento dos dados | **POST /consultas** - Dados da consulta salvos corretamente | Médio |

### **CT 4.2 - Como médico quero registrar procedimentos realizados para documentar tratamentos aplicados.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Médico autenticado registra procedimento válido | **POST /procedimentos** - Procedimento criado com sucesso, status 201 | Alto |
| C02 | Dono autenticado tenta registrar procedimento | **POST /procedimentos** - Acesso negado com erro 403 | Alto |
| C03 | Requisição sem token de autenticação | **POST /procedimentos** - Erro 401, token não fornecido | Alto |
| C04 | Validar armazenamento dos dados | **POST /procedimentos** - Dados do procedimento salvos corretamente | Médio |

### **CT 5.1 - Como QA quero implementar testes automatizados com framework robusto para garantir qualidade.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Implementar suite de testes com Mocha/Chai/SuperTest | **Framework de Testes** - 22 testes automatizados funcionais | Alto |
| C02 | Configurar execução via scripts npm | **package.json** - Scripts test:principais, test:auth, test:authorization | Alto |
| C03 | Validar isolamento entre testes | **Setup de Testes** - Limpeza automática do banco entre testes | Alto |
| C04 | Medir taxa de sucesso dos testes | **Execução de Testes** - 91% de taxa de sucesso alcançada | Médio |

### **CT 5.2 - Como QA quero criar helpers reutilizáveis para facilitar manutenção dos testes.**

| # | Condição | Severidade Esperada | Cenário |
|---|----------|-------------------|---------|
| C01 | Implementar helpers de configuração | **setup.js** - Configuração base de Chai e SuperTest | Alto |
| C02 | Criar fixtures de dados padronizados | **fixtures.js** - Dados de teste centralizados e reutilizáveis | Alto |
| C03 | Desenvolver utilitários de autenticação | **auth-helper.js** - Funções para login automatizado | Alto |
| C04 | Organizar estrutura de arquivos | **Estrutura** - Pasta helpers/ com utilitários bem definidos | Médio |

---

## 5. Ferramentas e Ambiente

### **🔧 Stack de Testes:**
- **Mocha**: Framework de testes JavaScript
- **Chai**: Biblioteca de assertions
- **SuperTest**: Cliente HTTP para testes de API
- **Postman**: Testes exploratórios e manuais
- **Node.js**: Runtime de execução

### **🌐 Ambiente de Execução:**
- **URL Base**: `http://localhost:3000`
- **Banco de Dados**: Em memória (isolamento total)
- **Autenticação**: JWT com HS256

### **📁 Estrutura de Arquivos:**
```
tests/supertest/
├── helpers/
│   ├── setup.js          # Configuração base dos testes
│   ├── fixtures.js       # Dados padronizados 
│   └── auth-helper.js    # Utilitários de autenticação
└── funcional/
    ├── autenticacao.test.js   # US1.1, US1.2, US1.3
    └── autorizacao.test.js    # US2.1, US2.2, US2.3, US3.1, US3.2, US4.1, US4.2
```

### **⚡ Comandos de Execução:**
```bash
npm run test:principais    # Testes essenciais (autenticação + autorização)
npm run test:auth          # Apenas testes de autenticação
npm run test:authorization # Apenas testes de autorização
npm test                   # Suite completa de testes funcionais
