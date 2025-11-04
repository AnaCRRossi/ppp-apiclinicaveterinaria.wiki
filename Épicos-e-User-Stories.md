# 🧩 Épicos e User Stories

Esta seção descreve os **épicos** e **histórias de usuário (user stories)** que compõem o escopo atual da **API Clínica Veterinária**, definindo as principais funcionalidades entregues e seus critérios de aceitação.

---

## 🩺 Épico 1 – Gestão de Médicos Veterinários

### 🧾 Descrição
Permitir o **cadastro e gerenciamento de médicos veterinários** na clínica, garantindo que cada profissional tenha suas informações armazenadas corretamente no sistema.

### 📖 User Stories

**US01 – Cadastro de Médico Veterinário**  
> Como **médico veterinário**, quero **cadastrar minhas informações profissionais** no sistema, para que eu possa ser identificado e realizar atendimentos.

**Critérios de Aceitação:**
- O sistema deve permitir o cadastro de um novo médico veterinário com **nome**, **e-mail**.  
- O endpoint deve retornar uma **confirmação de sucesso (status 201)**.  
- Caso falte alguma informação obrigatória, deve retornar um **erro de validação (status 400)**.

---

## 🐾 Épico 2 – Gestão de Pacientes (Pets)

### 🧾 Descrição
Permitir que **donos de animais** cadastrem e consultem informações sobre seus **pets**, vinculando-os a seus respectivos tutores.

### 📖 User Stories

**US02 – Cadastro de Paciente (Pet)**  
> Como **dono do pet**, quero **registrar um novo animal** no sistema, para que ele possa ser identificado e atendido na clínica.

**Critérios de Aceitação:**
- O sistema deve permitir o cadastro de um pet com **nome**, **espécie**, **idade** e **dono**.  
- O endpoint deve retornar uma **mensagem de sucesso (status 201)**.  
- Se o dono informado não existir, deve retornar **erro (status 404)**.  
- Todos os campos obrigatórios devem ser validados.

**US03 – Consulta de Pacientes**  
> Como **médico veterinário**, quero **consultar a lista de pets cadastrados**, para visualizar o histórico e informações dos pacientes.

**Critérios de Aceitação:**
- Deve ser possível listar todos os pets cadastrados.  
- Cada registro deve conter **nome, espécie, idade**.  
- O retorno deve ter **status 200** e formato **JSON**.

---

## 💉 Épico 3 – Gestão de Procedimentos

### 🧾 Descrição
Permitir o **cadastro e consulta de procedimentos clínicos**, garantindo que a clínica mantenha controle sobre os serviços oferecidos e realizados.

### 📖 User Stories

**US04 – Cadastro de Procedimento**  
> Como **médico veterinário**, quero **registrar novos procedimentos** realizados na clínica, para manter o histórico de atendimentos e serviços.

**Critérios de Aceitação:**
- O sistema deve permitir cadastrar um procedimento com **nome**, **descrição** e **valor**.  
- O endpoint deve retornar **status 201** e os dados cadastrados.  
- Caso haja campos obrigatórios ausentes, deve retornar **status 400**.

**US05 – Consulta de Procedimentos**  
> Como **dono do pet**, quero **consultar a lista de procedimentos**, para entender quais procedimentos foram realizados no meu pet.

**Critérios de Aceitação:**
- Deve ser possível listar todos os procedimentos cadastrados.  
- O retorno deve incluir **nome**, **descrição** e **valor**.  
- O endpoint deve retornar **status 200** em formato **JSON**.

---

## 👩‍⚕️ Épico 4 – Associação entre Donos e Pets

### 🧾 Descrição
Permitir o **cadastro de donos de animais** e associar seus respectivos pets, criando um vínculo essencial para os registros da clínica.

### 📖 User Stories

**US06 – Cadastro de Dono de Pet**  
> Como **médico veterinário**, quero **registrar um novo dono de pet**, para que os animais possam ser vinculados corretamente aos seus tutores.

**Critérios de Aceitação:**
- O sistema deve permitir cadastrar um dono com **nome** e **telefone**.  
- O retorno deve conter **status 201** e as informações do dono.  
- Campos obrigatórios devem ser validados, retornando **status 400** em caso de erro.

---

## 📊 Épico 5 – Qualidade e Testes

### 🧾 Descrição
Garantir a **qualidade e estabilidade da API** por meio de testes automatizados funcionais e de performance, assegurando o correto funcionamento dos endpoints e a resposta sob carga.

### 📖 User Stories

**US07 – Testes de Performance (K6)**  
> Como **QA**, quero **avaliar o desempenho da API sob diferentes níveis de carga**, para garantir que ela suporte múltiplos acessos simultâneos.

**Critérios de Aceitação:**
- Os testes devem ser executados com o **K6**, simulando diferentes estágios de carga.  
- Os resultados devem exibir métricas de **tempo de resposta**, **taxa de sucesso** e **erros**.  
- Os testes devem atender aos **limiares (thresholds)** definidos.

**US08 – Testes Funcionais (Mocha/Chai)**  
> Como **QA**, quero **validar os endpoints principais da API**, para garantir que retornem as respostas esperadas e sigam as regras de negócio.

**Critérios de Aceitação:**
- Os testes devem validar os endpoints de **cadastro e listagem** de médicos, pacientes e procedimentos.  
- Cada teste deve verificar o **status code**, **estrutura da resposta** e **mensagem retornada**.  
- Todos os testes devem rodar com sucesso, retornando **status “passed”** no terminal.

---

> 🧠 **Observação:**  
> Estas histórias representam o escopo funcional **implementado até o momento** e servem como base para futuras evoluções.

