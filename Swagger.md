# 🏥 API Clínica Veterinária

API RESTful para gerenciamento de clínica veterinária com sistema de autenticação e autorização baseado em roles (médico/dono).

## 🚀 Funcionalidades Implementadas

- ✅ **Sistema de Autenticação JWT** (médicos e donos de pets)
- ✅ **Controle de Acesso por Roles** (médicos: acesso completo | donos: acesso limitado aos próprios pets)
- ✅ **Gestão de Pets** (criação, listagem, busca e histórico)
- ✅ **Registro de Consultas** (médicos podem registrar e listar)
- ✅ **Registro de Procedimentos** (médicos podem registrar e listar)
- ✅ **Documentação Swagger** completa e interativa
- ✅ **Testes Automatizados** (22 testes com 91% de aprovação)
- ✅ **Armazenamento em Memória** (isolamento total para testes)

## 📋 Endpoints Disponíveis

### 🔐 **Autenticação**
- `POST /auth/medico/register` - Registrar médico veterinário
- `POST /auth/dono/register` - Registrar dono de pet
- `POST /auth/login` - Login (médico ou dono)

### 🐕 **Pets**
- `POST /pets` - Criar pet (apenas médico)
- `GET /pets` - Listar/buscar pets (médico: todos | dono: seus pets)
- `GET /pets/:id` - Obter pet específico e histórico

### 🏥 **Consultas**
- `POST /consultas` - Registrar consulta (apenas médico)
- `GET /consultas` - Listar todas as consultas (apenas médico)

### 💉 **Procedimentos**  
- `POST /procedimentos` - Registrar procedimento (apenas médico)
- `GET /procedimentos` - Listar todos os procedimentos (apenas médico)

## ⚙️ Como rodar

1. **Instale as dependências:**
   ```bash
   npm install
   ```

2. **Inicie a API:**
   ```bash
   npm start
   # ou para desenvolvimento (com auto-reload):
   npm run dev
   ```

3. **Execute os testes:**
   ```bash
   # Testes principais (autenticação + autorização)
   npm run test:principais
   
   # Todos os testes funcionais
   npm test
   
   # Testes específicos
   npm run test:auth        # Apenas autenticação
   npm run test:authorization  # Apenas autorização
   ```

4. **Acesse a documentação:**
   - **Swagger UI**: http://localhost:3000/docs

## 🧪 Testes Automatizados

Este projeto implementa uma **suíte completa de testes automatizados** utilizando **Mocha**, **Chai** e **SuperTest** para garantir a qualidade e confiabilidade da API.

### � **Estrutura dos Testes**

```
tests/
├── supertest/
│   ├── helpers/              # Utilitários de apoio
│   │   ├── setup.js         # Configuração base dos testes
│   │   ├── fixtures.js      # Dados de teste padronizados
│   │   └── auth-helper.js   # Utilitários de autenticação
│   └── funcional/           # Testes funcionais da API
│       ├── autenticacao.test.js  # Testes de login e registro
│       └── autorizacao.test.js   # Testes de controle de acesso
└── k6/                      # Testes de performance
```

### 🚀 **Scripts de Teste Disponíveis**

```bash
# 📊 PRINCIPAIS - Executa testes essenciais (autenticação + autorização)
npm run test:principais

# 🔄 TODOS - Executa toda a suíte de testes funcionais
npm test

# 🔐 ESPECÍFICOS - Executa testes por categoria
npm run test:auth          # Apenas autenticação (login, registro, validação)
npm run test:authorization # Apenas autorização (controle de acesso)
```
### 📈 **Como Interpretar os Resultados**

```bash
# Execução bem-sucedida mostra:
✔ Deve retornar 200 com um token em string quando usuario e senha válidos
✔ Deve permitir acesso para médico autenticado
✔ Deve negar acesso para dono de pet

# Bugs identificados mostram:
1) Deve retornar erro 400 quando email tem formato inválido
   AssertionError: expected 201 to equal 400
   
2) Deve retornar erro 400 quando nome está vazio  
   AssertionError: expected 201 to equal 400
```

Esta implementação representa um **caso realista** onde a maioria dos testes passa (91%), mas ainda existem alguns problemas de validação que foram identificados e documentados pelos testes.

## �️ Arquitetura da API

### **📁 Estrutura do Projeto**
```
src/
├── app.js                 # Servidor Express e configurações
├── controllers/           # Lógica de controle das rotas
│   ├── authController.js     # Autenticação (login/registro)
│   ├── petController.js      # Gestão de pets
│   ├── consultaController.js # Gerenciamento de consultas
│   └── procedimentoController.js # Gerenciamento de procedimentos
├── services/              # Regras de negócio
│   ├── authService.js        # Lógica de autenticação
│   ├── petService.js         # Lógica de pets
│   ├── consultaService.js    # Lógica de consultas
│   └── procedimentoService.js # Lógica de procedimentos
├── routes/                # Definição das rotas
│   ├── auth.js              # Rotas de autenticação
│   ├── pets.js              # Rotas de pets
│   ├── consultas.js         # Rotas de consultas
│   └── procedimentos.js     # Rotas de procedimentos
├── middlewares/           # Middlewares customizados
│   └── auth.js              # Middleware de autenticação/autorização
└── models/                # Modelo de dados
    └── db.js                # Banco de dados em memória
```
## 🛠️ Tecnologias Utilizadas

### **🔧 Backend**
- **Node.js** - Runtime JavaScript
- **Express.js** - Framework web minimalista
- **JWT** - Autenticação stateless
- **bcryptjs** - Hash de senhas
- **Morgan** - Logger de requisições HTTP
- **CORS** - Cross-Origin Resource Sharing

### **📚 Documentação**
- **Swagger/OpenAPI 3.0** - Documentação interativa da API
- **YAML** - Formato de configuração do Swagger

### **🧪 Testes**
- **Mocha** - Framework de testes JavaScript
- **Chai** - Biblioteca de assertions
- **SuperTest** - Cliente HTTP para testes de API


### **💾 Armazenamento**
- **Memória** - Banco de dados em memória para desenvolvimento e testes
- **Isolamento total** - Dados resetados a cada execução de teste

