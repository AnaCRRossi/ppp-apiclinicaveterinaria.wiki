## 🧪 Execução dos Testes Principais

Este relatório apresenta os resultados da execução dos testes automatizados da API da Clínica Veterinária, cobrindo as funcionalidades essenciais de **autenticação** e **autorização** do sistema.

## 📊 Resumo dos Resultados

| Métrica | Valor |
|---------|--------|
| **Total de Testes** | 22 |
| **✅ Testes Aprovados** | 20 (90,9%) |
| **❌ Testes Falhados** | 2 (9,1%) |
| **⏱️ Tempo de Execução** | ~657ms |
| **📅 Data da Execução** | 07/11/2025 |

## 🔍 Escopo dos Testes

Os testes cobrem as seguintes funcionalidades:

### 🔐 **Autenticação**
- Login de médicos e donos de pets
- Registro de novos usuários (médicos e donos)
- Validação de credenciais
- Geração e validação de tokens JWT

### 🛡️ **Autorização**
- Controle de acesso baseado em roles (médico/dono)
- Proteção de endpoints sensíveis
- Verificação de permissões específicas por tipo de usuário

## 🎯 Funcionalidades Testadas com Sucesso

- ✅ Login com credenciais válidas
- ✅ Rejeição de credenciais inválidas
- ✅ Registro de médicos e donos
- ✅ Prevenção de emails duplicados
- ✅ Controle de acesso às consultas (médicos only)
- ✅ Controle de acesso aos procedimentos (médicos only)
- ✅ Controle de criação de pets (médicos only)
- ✅ Validação de tokens JWT

## ⚠️ Pontos de Atenção

- ❌ **Validação de formato de email** - Sistema aceita emails com formato inválido
- ❌ **Validação de campos obrigatórios** - Sistema aceita nome vazio no registro

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Finalidade |
|------------|------------|
| **Mocha** | Framework de testes |
| **Chai** | Biblioteca de asserções |
| **Supertest** | Cliente HTTP para testes |
| **Mochawesome** | Geração de relatórios visuais |
| **Node.js** | Runtime de execução |

## 🚀 Como Executar os Testes

```bash
# Executar testes principais com relatório
npm run test:principais

# Executar apenas testes de autenticação
npm run test:auth

# Executar apenas testes de autorização
npm run test:authorization

# Evidências do relatório de testes

<img width="1155" height="621" alt="image" src="https://github.com/user-attachments/assets/847f85a6-249f-4f5a-b131-4534240c45bb" />

<img width="1141" height="481" alt="image" src="https://github.com/user-attachments/assets/8b8d76ba-0390-4f8b-937b-3255e9a296bc" />

<img width="1140" height="651" alt="image" src="https://github.com/user-attachments/assets/95c9975a-7856-4f1c-9f4d-2ad39515f1d6" />

<img width="1145" height="264" alt="image" src="https://github.com/user-attachments/assets/fed69930-01f1-4c6f-887c-d913162ea0b7" />

