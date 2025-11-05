# Plano de Testes - API Clínica Veterinária

**Missão**: Validar funcionalidades de autenticação, autorização e operações CRUD da API Clínica Veterinária através de testes exploratórios manuais utilizando Postman.

**ID do Plano**: TC-001  
**QA**: Ana Carolina de Rossi  
**Data**: Novembro/2025  
**Duração**: 2 horas  
**Ambiente**: localhost:3000  
**Ferramenta**: Postman  

---

## 🎯 **Objetivos dos Testes**

- **Primário**: Verificar se os controles de acesso funcionam corretamente entre perfis médico veterinário e dono
- **Secundário**: Validar operações básicas para cada tipo de usuário
- **Foco de Risco**: Falhas de autorização que permitam acesso indevido a funcionalidades e informações

---

## 🧪 **Áreas de Teste**

### **🔐 Autenticação e Registro**
- Registro e login de médicos veterinários
- Registro e login de donos de pets  
- Validação de emails duplicados
- Geração e uso de tokens JWT

### **🛡️ Autorização e Controle de Acesso**
- Controle de acesso baseado em perfis (médico vs dono)
- Proteção de endpoints específicos por perfil
- Validação de tokens em operações sensíveis

### **📝 Operações CRUD**
- Criação e consulta de pets
- Registro de consultas médicas
- Registro de procedimentos veterinários
- Operações de busca e listagem

---

## 🔍 **Registro de Execução dos Testes**

### **✅ Testes Executados**

| # | Caso de Teste | Método | Endpoint | Perfil de Usuário | Resultado Esperado | Resultado Obtido | Status |
|---|-----------|--------|----------|-----------|----------------|---------------|--------|
| 1 | Registrar médico veterinário | POST | `/auth/medico/register` | - | 201 Criado | 201 ✅ | PASSOU |
| 2 | Registro de médico com email já cadastrado | POST | `/auth/medico/register` | - | 400 Requisição Inválida | 400 ✅ | PASSOU |
| 3 | Registrar dono de pet | POST | `/auth/dono/register` | - | 201 Criado | 201 ✅ | PASSOU |
| 4 | Registrar dono de pet com email já usado | POST | `/auth/dono/register` | - | 400 Requisição Inválida | 400 ✅ | PASSOU |
| 5 | Login médico | POST | `/auth/login` | médico | 200 + token JWT | 200 ✅ | PASSOU |
| 6 | Login de dono | POST | `/auth/login` | dono | 200 + token JWT | 200 ✅ | PASSOU |
| 7 | Criar pet com login de médico | POST | `/pets` | médico | 201 Criado | 201 ✅ | PASSOU |
| 8 | Tentar cadastrar pet com token de dono | POST | `/pets` | dono | 403 Proibido | 403 ✅ | PASSOU |
| 9 | Buscar pet com login de médico | GET | `/pets` | médico | 200 + lista de pets | 200 ✅ | PASSOU |
| 10 | Buscar pet com login de dono | GET | `/pets` | dono | 200 + próprios pets | 200 ✅ | PASSOU |
| 11 | Registrar consulta com login de médico | POST | `/consultas` | médico | 201 Criado | 201 ✅ | PASSOU |
| 12 | Registrar consulta com login de dono | POST | `/consultas` | dono | 403 Proibido | 403 ✅ | PASSOU |
| 13 | Registrar procedimento com login de médico | POST | `/procedimentos` | médico | 201 Criado | 201 ✅ | PASSOU |
| 14 | Registrar procedimento com login de dono | POST | `/procedimentos` | dono | 403 Proibido | 403 ✅ | PASSOU |

---

## 📊 **Resumo dos Resultados**

### **Resultados Gerais**
- **Total de Testes Executados**: 14
- **Aprovados**: 14 ✅
- **Falharam**: 0 ❌
- **Taxa de Sucesso**: 100%

### **Resultados por Categoria**

| Categoria | Testes | Aprovados | Falharam | Taxa de Sucesso |
|----------|-------|--------|--------|--------------|
| **Autenticação** | 6 | 6 ✅ | 0 | 100% |
| **Autorização** | 6 | 6 ✅ | 0 | 100% |
| **Operações CRUD** | 2 | 2 ✅ | 0 | 100% |

---

## 🎯 **Principais Descobertas**

### **✅ Descobertas Positivas**
1. **Autenticação Funcionando Corretamente**
   - Todos os fluxos de registro de usuário funcionando adequadamente
   - Geração e validação de tokens JWT funcionando conforme esperado
   - Tratamento adequado de erros para emails duplicados

2. **Controles de Autorização Eficazes**
   - Controle de acesso baseado em perfis implementado corretamente
   - Equipe médica (médico) tem acesso completo às operações clínicas
   - Donos de pets (dono) adequadamente restritos de funções clínicas
   - Respostas claras 403 Proibido para tentativas de acesso não autorizado

3. **Operações CRUD Funcionais**
   - Criação e recuperação de pets funcionando corretamente
   - Registro de consultas e procedimentos adequadamente protegido
   - Filtragem de dados apropriada baseada no perfil do usuário

### **🔍 Cobertura de Riscos**
- **Risco de Segurança**: ✅ Nenhum acesso não autorizado detectado
- **Integridade de Dados**: ✅ Acesso a dados baseado em perfil adequadamente aplicado  
- **Bypass de Autenticação**: ✅ Nenhuma vulnerabilidade de autenticação encontrada

---

## 📝 **Conclusão do Plano de Testes**

**Missão Cumprida**: ✅ **CONCLUÍDA**

A API Clínica Veterinária demonstra **controles de segurança robustos** e **gerenciamento adequado de acesso baseado em perfis**. Todos os mecanismos de autenticação e autorização testados estão funcionando conforme projetado, fornecendo controles de acesso apropriados entre equipe médica e donos de pets.

**Nível de Confiança**: **ALTO** - A API está pronta para integração frontend com controles confiáveis de autenticação e autorização.

**Avaliação de Risco**: **BAIXO** - Nenhuma vulnerabilidade de segurança ou bypass de autorização descoberto durante os testes.

---
## **Evidências dos testes**

1 - Registrar médico veterinário

<img width="886" height="365" alt="image" src="https://github.com/user-attachments/assets/729fdc3b-ea7d-4491-919a-78352bb41e14" />

2 - Registro de médico com email já cadastrado

<img width="886" height="396" alt="image" src="https://github.com/user-attachments/assets/f6d9625f-9a50-4772-966a-0d93c9351a12" />

3 - Registrar dono de pet

<img width="886" height="381" alt="image" src="https://github.com/user-attachments/assets/a1911ad7-d093-4357-9779-680b1556dfd1" />

4 - Registrar dono de pet com email já usado

<img width="886" height="365" alt="image" src="https://github.com/user-attachments/assets/ab9a855f-10d2-40df-855c-7e111b135c87" />

5 - Login médico

<img width="886" height="387" alt="image" src="https://github.com/user-attachments/assets/20ccf3b4-78a6-48c8-b483-025b8c47bb63" />

6 - Login de dono

<img width="886" height="390" alt="image" src="https://github.com/user-attachments/assets/c2929fd2-6f35-4236-b03e-2e463c83a0a0" />

7 - Criar pet com login de médico

<img width="886" height="392" alt="image" src="https://github.com/user-attachments/assets/3d3c796e-4f7e-4e5c-8e34-dd72d779a51f" />

8 - Tentar cadastrar pet com token de dono

<img width="886" height="359" alt="image" src="https://github.com/user-attachments/assets/3e9c23b6-3507-4ebd-b006-09af6efa318d" />

9 - Buscar pet com login de médico

<img width="886" height="361" alt="image" src="https://github.com/user-attachments/assets/3d71221a-748d-4fdc-88d5-521b42150339" />

10 - Buscar pet com login de dono

<img width="886" height="344" alt="image" src="https://github.com/user-attachments/assets/661fda5d-14a8-4652-a6c5-06a151a01742" />

11 - Registrar consulta com login de médico

<img width="886" height="375" alt="image" src="https://github.com/user-attachments/assets/5572e9b6-3e0f-431c-868e-66c00a73ba7c" />

12 - Registrar consulta com login de dono

<img width="886" height="333" alt="image" src="https://github.com/user-attachments/assets/012d717c-46cd-441f-8145-f8822289502a" />

13 - Registrar procedimento com login de médico

<img width="886" height="366" alt="image" src="https://github.com/user-attachments/assets/c745b3ca-738b-490d-b135-54963c7782cc" />

14 - Registrar procedimento com login de dono

<img width="886" height="358" alt="image" src="https://github.com/user-attachments/assets/a480f613-3913-4909-be59-3eba7ad85776" />
