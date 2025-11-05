# 🧪 Condições de Teste – API Clínica Veterinária

As Condições de Teste foram definidas com base na análise da estrutura e documentação das regras de negócio da **API Clínica Veterinária**.  
O objetivo é garantir que todas as funcionalidades implementadas atendam aos critérios de qualidade esperados, assegurando o correto funcionamento dos endpoints de cadastro, consulta e relacionamento entre médicos, pacientes e procedimentos.

condição é só uma ideia e ao plano é mais especifico
---

## 🩺 Épico 1 – Gestão de Médicos Veterinários

### User Story 1.1  
> Como **médico veterinário**, quero **cadastrar minhas informações profissionais** no sistema, para que eu possa ser identificado e realizar atendimentos.

| ID    | Descrição                                                                                                     | Prioridade |
|:------|:-------------------------------------------------------------------------------------------------------------|:-----------:|
| CT01  | Validar cadastro de médico veterinário com **nome e e-mail**, deve cadastrar com sucesso.                    | 🔴 Alta |
| CT02  | Verificar se o sistema **impede cadastro de médicos duplicados** com o mesmo e-mail.                         | 🔴 Alta |
| CT03  | Verificar se **campos obrigatórios não preenchidos** retornam erro de validação (`status 400`).              | 🔴 Alta |
| CT04  | Validar se o **endpoint retorna status 201** e as informações corretas após o cadastro.                      | 🟡 Média |
| CT05  | Verificar se o **e-mail inválido** retorna erro de validação.                                                | 🟡 Média |

---

## 🐾 Épico 2 – Gestão de Pacientes (Pets)

### User Story 2.1  
> Como **dono do pet**, quero **registrar um novo animal** no sistema, para que ele possa ser identificado e atendido na clínica.

| ID    | Descrição                                                                                                        | Prioridade |
|:------|:----------------------------------------------------------------------------------------------------------------|:-----------:|
| CT06  | Validar cadastro de pet com **nome, espécie, idade e dono**, deve cadastrar com sucesso (`status 201`).         | 🔴 Alta |
| CT07  | Verificar se o sistema **impede o cadastro** quando o dono informado **não existe** (`status 404`).             | 🔴 Alta |
| CT08  | Validar que **campos obrigatórios** não preenchidos retornam erro de validação (`status 400`).                  | 🔴 Alta |
| CT09  | Confirmar se o **pet é corretamente vinculado ao dono** no banco de dados.                                      | 🟡 Média |
| CT10  | Validar se o **endpoint de listagem de pets** retorna os dados esperados (`status 200`).                        | 🟢 Baixa |

---

## 💉 Épico 3 – Gestão de Procedimentos

### User Story 3.1  
> Como **médico veterinário**, quero **registrar novos procedimentos** realizados na clínica, para manter o histórico de atendimentos e serviços.

| ID    | Descrição                                                                                                       | Prioridade |
|:------|:---------------------------------------------------------------------------------------------------------------|:-----------:|
| CT11  | Validar cadastro de procedimento com **nome, descrição e valor**, deve cadastrar com sucesso (`status 201`).    | 🔴 Alta |
| CT12  | Verificar se o sistema **retorna erro** quando algum campo obrigatório não é informado (`status 400`).          | 🔴 Alta |
| CT13  | Validar que **procedimentos duplicados** (mesmo nome) não são aceitos.                                          | 🟡 Média |
| CT14  | Verificar se o endpoint de **listagem de procedimentos** retorna todos os registros (`status 200`).             | 🟢 Baixa |

---

## 👩‍⚕️ Épico 4 – Cadastro de Donos

### User Story 4.1  
> Como **médico veterinário**, quero **registrar um novo dono de pet**, para que os animais possam ser vinculados corretamente aos seus tutores.

| ID    | Descrição                                                                                              | Prioridade |
|:------|:------------------------------------------------------------------------------------------------------|:-----------:|
| CT15  | Validar cadastro de dono com **nome e telefone**, deve cadastrar com sucesso (`status 201`).          | 🔴 Alta |
| CT16  | Verificar se **campos obrigatórios** não preenchidos retornam erro de validação (`status 400`).       | 🔴 Alta |
| CT17  | Confirmar se o **telefone é válido** e segue o formato esperado.                                      | 🟡 Média |
| CT18  | Validar se o endpoint **retorna os dados corretos** após o cadastro.                                  | 🟢 Baixa |

---

## 🧪 Épico 5 – Qualidade e Testes

### User Story 5.1  
> Como **QA**, quero **avaliar o desempenho da API sob diferentes níveis de carga**, para garantir estabilidade sob uso intenso.

| ID    | Descrição                                                                                                 | Prioridade |
|:------|:----------------------------------------------------------------------------------------------------------|:-----------:|
| CT19  | Executar testes de performance com **K6** simulando diferentes estágios de carga.                         | 🔴 Alta |
| CT20  | Validar se os **thresholds definidos** (tempo de resposta e taxa de sucesso) são atingidos.               | 🔴 Alta |
| CT21  | Registrar métricas de **tempo médio de resposta e número de falhas**.                                    | 🟡 Média |

### User Story 5.2  
> Como **QA**, quero **validar os endpoints principais da API com testes funcionais automatizados**, para garantir que estão retornando as respostas esperadas.

| ID    | Descrição                                                                                              | Prioridade |
|:------|:------------------------------------------------------------------------------------------------------|:-----------:|
| CT22  | Criar testes automatizados com **Mocha/Chai** para validar os endpoints principais.                   | 🔴 Alta |
| CT23  | Garantir que todos os testes retornem **status “passed”** no terminal.                                | 🔴 Alta |
| CT24  | Verificar que os testes cobrem **cadastro e listagem** de médicos, pets, procedimentos e donos.       | 🟡 Média |
| CT25  | Registrar resultados e evidências dos testes funcionais.                                              | 🟢 Baixa |

---


