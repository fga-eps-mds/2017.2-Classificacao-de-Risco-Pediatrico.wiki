## Período

**Data de Início**: 15 de Outubro de 2017

**Data de Término**: 21 de Outubro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 26 pontos de história

**Débito**: 33 pontos de história

## 1 - Papéis

|Papel|Membros|
|:---:|:----:|
|Scrum Master|Marcelo Cristiano|
|Product Owner|Marco Kuroiva|
|Developers| **GPP:** Anderson Silva, Johnatan Alves e Thiago Lima. <br>**MDS:** Bruno Dantas, João Vitor, Lucas Oliveira, Martha Dantas, Paulo Vitor, Victor Gomide, Diego Resende|

## 2 - Backlog da Sprint
### 2.1 
|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|TS07|Refatorar navegação entre páginas|8 pontos|
|TS08|Refatorar front end|13 pontos|
|TS09|Filtrar acesso as páginas pelo login|5 pontos|

**Total : 26 pontos**

### 2.2 Débito Acumulado

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US02|Excluir usuário|8 pontos|
|US04|Editar cadastro de paciente|8 pontos|
|US05|Adicionar a fila|3 ponto|
|US06|Selecionar o paciente a ser classificado|3 pontos|
|US07|Visualizar cadastro de paciente|3 pontos|
|TS02|Testar Views|8 pontos|

**Total : 33 pontos**

## 3 - Detalhamento das Histórias

### TS07 - Refatorar navegação entre páginas

Eu, como desenvolvedor, desejo refatorar a navegação das páginas para melhorar a usabilidade da aplicação.

Critérios de aceitação:
1. Todas as páginas devem possuir um link para página principal.
2. Cada pagina deve ser linkada a pelo menos uma pagina.

### TS08 - Refatorar front end

Eu, como desenvolvedor, desejo refatorar o front end de algumas telas para que melhorar o visual e a usabilidade da aplicação.

Critérios de aceitação:
1. Refatorar tela de login
1. Refatorar tela de cadastro de Atendente e Recepcionista
1. Refatorar a tela de Administrador
1. Refatorar a tela de classificação de risco
1. Refatorar a tela de listar staff

### TS09 - Filtrar acesso as páginas pelo login
Eu, como desenvolvedor, desejo realizar autenticação das páginas para controlar os seus acessos.

Critérios de aceitação:
1.  Qualquer página que deveria ser acessada por um usuário logado deve redirecionar para a home caso não tenha um usuário logado.

### US02 - Excluir Usuário

Eu, como administrador, desejo remover qualquer usuário do sistema para que possa manter o cadastro atualizado.

Critérios de aceitação:
1. Implementar exibição de uma lista de funcionários.
1. Implementar um sistema de busca pelo ID de usuário do funcionário.
1. O funcionário excluído não deve mais existir no banco de dados.
1. Realizar testes unitários.

### US04 - Editar Cadastro de Paciente

Eu, como recepcionista ou atendente ou administrador, desejo editar cadastros de pacientes, para poder atualizar as suas informações.

Critérios de Aceitação:
1. Implementar a exibição de uma lista de pacientes.
1. Implementar um sistema de busca pelo CPF do paciente.
1. Implementar templates para a edição.
1. Os dados alterados devem ser atualizados no banco de dados.
1. Realizar testes unitários.

### US05 - Adicionar Fila

Eu, como recepcionista ou atendente ou administrador, desejo adicionar um paciente à fila para que ele possa ser classificado.

Critérios de Aceitação:
1. Template com lista de pacientes cadastrados.
1. Adicionar paciente a fila para ser classificado.
1. Implementar template da pacientes na fila.
1. Adicionar paciente a fila automaticamente depois de cadastrá-lo.
1. Refatorar para o novo layout.
1. Implementar testes unitários.

### US06 - Selecionar o paciente a ser classificado

Eu, como atendente ou administrador, desejo selecionar um paciente da fila de classificação para ser classificado.

Critérios de Aceitação:
1. Selecionar um paciente da lista para ser classificado.
1. Refatorar para o novo layout.
1. Implementar testes unitários.


### US07 - Visualizar Cadastro de Paciente

Eu, como recepcionista ou atendente ou administrador, desejo acessar o cadastro do paciente para visualizar seus dados.

Critérios de Aceitação:
1. Template com todos os dados do paciente selecionado (show_patient).
1. Implementar testes unitários.

## 4 - Pareamento

Na sprint 3, manteve-se a técnica pair programming. Ela foi feita pelo nosso quadro de conhecimento. E dessa vez, além do quadro de pareamento, tentamos ver a compatibilidade de horário de cada dupla para poder melhorar a nossa produtividade.

![Conhecimento2](https://i.imgur.com/6jdL5zW.png)

![Pareamento2](https://i.imgur.com/vWdVBKS.png)