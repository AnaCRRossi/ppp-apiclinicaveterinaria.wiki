# 🧪 Plano e Estratégia de Testes

---

## 1. Épico e Estimativa Geral de Esforço em Testes

| Épico | Esforço |
|:--|:--:|
| Gestão de Médicos Veterinários | Alto |
| Gestão de Pacientes (Pets) | Alto |
| Gestão de Procedimentos | Médio |
| Cadastro de Donos | Médio |
| Qualidade e Testes (K6 / Mocha-Chai) | Alto |

---

## 2. User Stories e Estimativa de Esforço em Testes

### 🩺 Épico 1: Gestão de Médicos Veterinários

| Código | Descrição | Esforço |
|:--|:--|:--:|
| US01 | Como médico veterinário, quero cadastrar minhas informações profissionais no sistema, para que eu possa ser identificado e realizar atendimentos. | Alto |

---

### 🐾 Épico 2: Gestão de Pacientes (Pets)

| Código | Descrição | Esforço |
|:--|:--|:--:|
| US02 | Como dono do pet, quero registrar um novo animal no sistema, para que ele possa ser identificado e atendido na clínica. | Alto |
| US03 | Como médico veterinário, quero consultar a lista de pets cadastrados, para visualizar o histórico e informações dos pacientes. | Médio |

---

### 💉 Épico 3: Gestão de Procedimentos

| Código | Descrição | Esforço |
|:--|:--|:--:|
| US04 | Como médico veterinário, quero registrar novos procedimentos realizados na clínica, para manter o histórico de atendimentos e serviços. | Médio |
| US05 | Como dono do pet, quero consultar a lista de procedimentos disponíveis, para entender quais serviços a clínica oferece. | Baixo |

---

### 👩‍⚕️ Épico 4: Cadastro de Donos

| Código | Descrição | Esforço |
|:--|:--|:--:|
| US06 | Como médico veterinário, quero registrar um novo dono de pet, para que os animais possam ser vinculados corretamente aos seus tutores. | Médio |

---

### 🧪 Épico 5: Qualidade e Testes

| Código | Descrição | Esforço |
|:--|:--|:--:|
| US07 | Como QA, quero avaliar o desempenho da API sob diferentes níveis de carga, para garantir estabilidade sob uso intenso. | Alto |
| US08 | Como QA, quero validar os endpoints principais da API com testes funcionais automatizados, para garantir que estão retornando as respostas esperadas. | Alto |

---

## 3. Estratégia de Testes

A estratégia adotada visa garantir **cobertura total das principais funcionalidades** da API Clínica Veterinária, com foco em qualidade, rastreabilidade e desempenho.

| Tipo de Teste | Objetivo | Ferramenta / Abordagem |
|:--|:--|:--|
| **Teste Funcional Automatizado** | Validar comportamento dos endpoints e regras de negócio. | Mocha / Chai |
| **Teste de Performance e Carga** | Avaliar o tempo de resposta e estabilidade sob carga. | K6 |
| **Teste de Integração** | Validar interação entre módulos e endpoints relacionados. | Postman / Scripts JS |
| **Teste de Validação de Dados** | Garantir consistência nas respostas JSON e no banco. | Chai Assertions |
| **Teste Manual Exploratório** | Verificar fluxos e comportamentos não automatizados. | Postman |

---

## 4. Critérios de Aceitação Geral

- Todos os endpoints principais devem retornar **status HTTP correto** (`200`, `201`, `400`, `404`).  
- Todos os testes automatizados devem ter resultado **“passed”**.  
- O sistema deve manter **tempo médio de resposta < 500ms** nos testes de carga.  
- Nenhum erro crítico deve ocorrer durante a execução dos testes.  
- A documentação deve refletir a versão atual da API e suas rotas disponíveis.

---

## 5. Ferramentas e Ambiente de Teste

| Categoria | Ferramenta / Versão |
|:--|:--|
| Linguagem | JavaScript (Node.js) |
| Framework de API | Express |
| Testes Funcionais | Mocha / Chai |
| Testes de Performance | K6 |
| Gerenciamento de Versão | GitHub |
| Ambiente de Execução | Localhost (Node.js) / Simulação via Insomnia ou Postman |

---
# 🧭 Tabela de Rastreabilidade de Testes – API Clínica Veterinária

A tabela a seguir apresenta o relacionamento entre os **épicos, histórias de usuário, condições de teste e tipos de testes**, demonstrando o nível de cobertura atual e rastreabilidade de qualidade da **API Clínica Veterinária**.

---

| Épico | User Story | Condições de Teste (CTs) | Tipo de Teste | Status |
|:--|:--|:--|:--|:--:|
| 🩺 Gestão de Médicos Veterinários | US01 - Cadastro de Médico | CT01 – CT05 | Teste Funcional Automatizado (Mocha/Chai) | ⚙️ Em andamento |
| 🐾 Gestão de Pacientes (Pets) | US02 - Cadastro de Paciente | CT06 – CT08 | Teste Funcional Automatizado (Mocha/Chai) | ⚙️ Em andamento |
| 🐾 Gestão de Pacientes (Pets) | US03 - Consulta de Pacientes | CT09 – CT10 | Teste Manual / Automatizado | ⏳ Planejado |
| 💉 Gestão de Procedimentos | US04 - Cadastro de Procedimento | CT11 – CT13 | Teste Funcional Automatizado (Mocha/Chai) | ⚙️ Em andamento |
| 💉 Gestão de Procedimentos | US05 - Consulta de Procedimentos | CT14 | Teste Funcional Automatizado | ⚙️ Em andamento |
| 👩‍⚕️ Cadastro de Donos | US06 - Cadastro de Dono | CT15 – CT18 | Teste Funcional Automatizado (Mocha/Chai) | ⚙️ Em andamento |
| 🧪 Qualidade e Testes | US07 - Teste de Performance | CT19 – CT21 | Teste de Performance (K6) | ✅ Concluído |
| 🧪 Qualidade e Testes | US08 - Testes Funcionais | CT22 – CT25 | Teste Funcional Automatizado (Mocha/Chai) | ⚙️ Em andamento |
| 🧪 Qualidade e Testes | — | — | Teste de Integração (Postman / Scripts JS) | ⏳ Planejado |
| 🧪 Qualidade e Testes | — | — | Teste Exploratório (Manual) | ⏳ Planejado |

---

## 📊 Legenda de Status

| Símbolo | Significado |
|:--:|:--|
| ✅ | Teste implementado e executado com sucesso |
| ⚙️ | Teste parcialmente implementado ou em execução |
| ⏳ | Teste planejado, ainda não iniciado |
| ❌ | Teste falhou ou precisa ser refeito |

---