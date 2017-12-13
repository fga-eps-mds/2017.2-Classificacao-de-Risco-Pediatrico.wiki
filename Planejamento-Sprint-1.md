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

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US05|Adicionar a fila|3 ponto|
|US06|Selecionar o paciente a ser classificado|3 pontos|
|US07|Visualizar cadastro de paciente|3 pontos|
|TS04|Adicionar dependências de machine learning|13 pontos|
|TS05|Implementar machine learning|5 pontos|
|TS06|Retirar MultiModelFormView|3 pontos|

**Total : 30 pontos**

## 3 - Débito

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US02|Excluir usuário|8 pontos|
|US03|Cadastro de paciente|5 pontos|
|US04|Editar cadastro de paciente|8 pontos|
|TS02|Testar Views|8 pontos|
|TS03|Separar login|21 pontos|

**Total : 50 pontos**

## 4 - Detalhamento das Histórias

### US05 - Adicionar Fila

<p align = "justify"> Eu, como recepcionista ou atendente ou administrador, desejo adicionar um paciente à fila para que ele possa ser classificado.

**Critérios de aceitação:**
- [ ] Template com lista de pacientes cadastrados.
- [ ] Adicionar paciente a fila para ser classificado.
- [ ] Implementar template da pacientes na fila.
- [ ] Adicionar paciente a fila automaticamente depois de cadastrá-lo.
- [ ] Implementar testes unitários.

### US06 - Selecionar o paciente a ser classificado

<p align = "justify"> Eu, como atendente ou administrador, desejo selecionar um paciente da fila de classificação para ser classificado.

**Critérios de aceitação:**
- [ ] Selecionar um paciente da lista para ser classificado.
- [ ] Implementar testes unitários.

### US07 - Visualizar Cadastro de Paciente

<p align = "justify"> Eu, como recepcionista ou atendente ou administrador, desejo acessar o cadastro do paciente para visualizar seus dados.

**Critérios de aceitação:**
- [ ] Template com todos os dados do paciente selecionado (show_patient).
- [ ] Implementar testes unitários.

### TS04 - Adicionar dependências de machine learning

<p align = "justify"> Eu, como desenvolvedor, desejo adicionar dependências do machine learning para implementar a classificação de risco. 

**Critérios de aceitação:**
- [ ] Adicionar todas as dependências para implementar o machine learning no projeto.

### TS05 - Implementar machine learning

<p align = "justify"> Eu, como desenvolvedor, desejo implementar o algoritmo de machine learning para que a classificação possa ser realizada. 

**Critérios de aceitação:**
- [ ] Implementar algoritmo para realizar machine learning no projeto.

### TS06 - Retirar MultiModelFormView

<p align = "justify"> Eu, como desenvolvedor, desejo retirar MultiModelFormView de todas models para melhor compreensão do código por parte do time.

**Critérios de aceitação:**
- [ ] Refatorar view para realizar cadastro sem utilizar MultiModelFormView.
- [ ] Template show_patient mostrar os dados do paciente.
- [ ] Teste unitário.

## 5 - Pareamento

<p align = "justify"> A programação pareada é uma técnica do desenvolvimento ágil que consiste em dois programadores trabalhando em um mesmo código e ao mesmo tempo, de modo que um escreve o código e o outro revisa, e estes papés são alternados constantemente.

<p align = "justify"> Por se tratar de uma forma bastante efetiva de compartilhamento de conhecimento, para a Sprint 1, a equipe de GPP definiu como critério na escolha dos pares o quadro de conhecimento. Sendo assim, os membros com maior nível de conhecimento geral das tecnologias do projeto pareavam com os que têm menor conhecimento, buscando o nivelamento e a integração de todos os membros. E também não repetindo o pareamento.

![Conhecimento0](images/sprint_1/conhecimento_s1.png)

![Pareamento0](images/sprint_1/pareamento_s1.png)