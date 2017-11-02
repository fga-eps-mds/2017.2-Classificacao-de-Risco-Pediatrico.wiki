## Período

**Data de Início**: 08 de Outubro de 2017

**Data de Término**: 14 de Outubro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 30 pontos de história

**Débito**: 50 pontos de história

## 1 - Papéis

|Papel|Membros|
|:---:|:----:|
|Scrum Master|Thiago Lima|
|Product Owner|Anderson Silva|
|Developers| **GPP:** Johnatan Alves, Marcelo Cristiano e Marco Kuroiva. <br>**MDS:** Bruno Dantas, João Vitor, Lucas Oliveira, Martha Dantas, Paulo Vitor, Victor Gomide, Diego Resende|

## 2 - Backlog da Sprint

### 2.1
|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US05|Adicionar a fila|3 ponto|
|US06|Selecionar o paciente a ser classificado|3 pontos|
|US07|Visualizar cadastro de paciente|3 pontos|
|TS04|Adicionar dependências de machine learning|13 pontos|
|TS05|Implementar machine learning|5 pontos|
|TS06|Retirar MultiModelFormView|3 pontos|

**Total : 30 pontos**

### 2.2
**Débito**

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US02|Excluir usuário|8 pontos|
|US03|Cadastro de paciente|5 pontos|
|US04|Editar cadastro de paciente|8 pontos|
|TS02|Testar Views|8 pontos|
|TS03|Separar login|21 pontos|

**Total : 50 pontos**

## 3 - Detalhamento das Histórias

### US02 - Excluir usuário

Eu, como administrador, quero remover qualquer usuário do sistema para que possa manter o cadastro atualizado.

**Critérios de Aceitação:**

- [ ] Implementar exibição de uma lista de funcionários.
- [ ] Implementar um sistema de busca pelo ID de usuário do funcionário.
- [ ] O funcionário excluído não deve mais existir no banco de dados.
- [ ] Realizar testes unitários.

### US03 - Cadastro de Paciente

Eu, como recepcionista ou atendente ou administrador, desejo cadastrar as informações dos pacientes para tê-los registrados no sistema.

**Critérios de Aceitação:**

- [ ] Implementar templates para o cadastro de um paciente.
- [ ] O paciente cadastrado deve ser registrado no banco de dados.
- [ ] Garantir que Recepcionista, Atendente e Administrador podem cadastrar um paciente.
- [ ] Realizar testes unitários.

### US04 - Editar Cadastro de Paciente

Eu, como recepcionista ou atendente ou administrador, desejo editar cadastros de pacientes, para  poder atualizar as suas informações. 

**Critérios de Aceitação:**

- [ ] Implementar a exibição de uma lista de pacientes.
- [ ] Implementar um sistema de busca pelo CPF do paciente.
- [ ] Implementar templates para a edição.
- [ ] Os dados alterados devem ser atualizados no banco de dados.
- [ ] Realizar testes unitários.

### US05 - Adicionar Fila

Eu, como recepcionista ou atendente ou administrador, desejo adicionar um paciente à fila para que ele possa ser classificado.

**Critérios de aceitação:**
- [ ] Template com lista de pacientes cadastrados.
- [ ] Adicionar paciente a fila para ser classificado.
- [ ] Implementar template da pacientes na fila.
- [ ] Adicionar paciente a fila automaticamente depois de cadastrá-lo.
- [ ] Implementar testes unitários.

### US06 - Selecionar o paciente a ser classificado

Eu, como atendente ou administrador, desejo selecionar um paciente da fila de classificação para ser classificado.

**Critérios de aceitação:**
- [ ] Selecionar um paciente da lista para ser classificado.
- [ ] Implementar testes unitários.

### US07 - Visualizar Cadastro de Paciente

Eu, como recepcionista ou atendente ou administrador, desejo acessar o cadastro do paciente para visualizar seus dados.

**Critérios de aceitação:**
- [ ] Template com todos os dados do paciente selecionado (show_patient).
- [ ] Implementar testes unitários.

### TS03 - Separar Login

Eu, como desenvolvedor, desejo separar o login dos usuários para que eles possam realizar apenas as suas funções.

**Critérios de Aceitação:**
- [ ] O sistema deve identificar o tipo de usuário após o seu login.
- [ ] Alterar o template de login removendo as abas.
- [ ] O usuário deve ser redirecionado para a página correspondente ao seu tipo.
- [ ] Realizar testes.

### TS04 - Adicionar dependências de machine learning

Eu, como desenvolvedor, desejo adicionar dependências do machine learning para implementar a classificação de risco. 

**Critérios de aceitação:**
- [ ] Adicionar todas as dependências para implementar o machine learning no projeto.

### TS05 - Implementar machine learning

Eu, como desenvolvedor, desejo implementar o algoritmo de machine learning para que a classificação possa ser realizada. 

**Critérios de aceitação:**
- [ ] Implementar algoritmo para realizar machine learning no projeto.

### TS06 - Retirar MultiModelFormView

Eu, como desenvolvedor, desejo retirar MultiModelFormView de todas models para melhor compreensão do código por parte do time.

**Critérios de aceitação:**
- [ ] Refatorar view para realizar cadastro sem utilizar MultiModelFormView.
- [ ] Template show_patient mostrar os dados do paciente.
- [ ] Teste unitário.

## 4 - Pareamento

A programação pareada é uma técnica do desenvolvimento ágil que consiste em dois programadores trabalhando em um mesmo código e ao mesmo tempo, de modo que um escreve o código e o outro revisa, e estes papés são alternados constantemente.

Por se tratar de uma forma bastante efetiva de compartilhamento de conhecimento, para a Sprint 1, a equipe de GPP definiu como critério na escolha dos pares o quadro de conhecimento. Sendo assim, os membros com maior nível de conhecimento geral das tecnologias do projeto pareavam com os que têm menor conhecimento, buscando o nivelamento e a integração de todos os membros. E também não repetindo o pareamento.

![Conhecimento0](images/sprint_1/conhecimento_s1.png)

![Pareamento0](images/sprint_1/pareamento_s1.png)