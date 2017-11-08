## Período

**Data de Início**: 06 de Novembro de 2017

**Data de Término**: 12 de Novembro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 48 pontos
**Débito**: 

## 1 - Papéis

|Papel|Membros|
|:---:|:----:|
|Scrum Master|Anderson Silva|
|Product Owner|Martha Dantas|
|Developers| **GPP:** Jhonatan Alves, Marcelo Cristiano, Marco Kuroiva e Thiago Lima . <br>**MDS:** Bruno Dantas, João Vitor, Lucas Oliveira, Paulo Vitor, Victor Gomide, Diego Resende|

## 2 - Backlog da Sprint

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US22|Selecionar sintomas dos pacientes com idades entre 2 meses e 3 anos|3 pontos|
|US23|Selecionar sintomas dos pacientes com idade entre 3 e 10 anos|3 pontos|
|US24|Selecionar sintomas dos pacientes com idade acima de 10 anos|3 pontos|
|US27|Implementar machine learning (2 meses a 3 anos)|8 pontos|
|US28|Implementar machine learning(3 anos a 10 anos) |5 pontos|
|US29|Implementar machine learning (acima de 10 anos)|5 pontos|
|US34|Refatorar Layout da Lista de Pacientes Não Classificados|5 pontos|
|US35|Refatorar Landing Page|8 pontos|
|US37|Refatorar Cadastro de Usuário|8 pontos|

**Total : 48 pontos**

## 3 - Débito Acumulado

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|TS02|Testar Views|8 pontos|
|TS10|Configurar testes funcionais|5 pontos|
|US36|Refatorar Cadastro|8 pontos|
|TS13|Integrar fontend e backend do machine learning|13 pontos|


**Total : 34 pontos**

## 4 - Detalhamento das Histórias


### US22 - Selecionar sintomas dos pacientes com idade entre 2 meses a 3 anos - Administrador ou Atendente

Eu, como administrador ou atendente, desejo selecionar os sintomas para que possa realizar a classificação do paciente com idade entre entre 2 meses a 3 anos.

Critérios de Aceitação:
 1. Clicar no nome do paciente para abrir a modal de classificação.
 2. A classificação tem quer ser feita em uma tela modal.
 3. O layout tem que estar de acordo com o estipulado.
 4. O layout deve ser responsivo.
 5. Os sintomas tem que ser selecionados com botões que mudam de cor de acordo quando selecionados.
 6. A modal deve está em uma template separada.

### US23 - Selecionar sintomas dos pacientes com idade entre 3 a 10 anos - Administrador ou Atendente

Eu, como administrador ou atendente, desejo selecionar os sintomas para que possa realizar a classificação do paciente com idade entre entre 3 a 10 anos.

Critérios de Aceitação:
 1. Clicar no nome do paciente para abrir a modal de classificação.
 2. A classificação tem quer ser feita em uma tela modal.
 3. O layout tem que estar de acordo com o estipulado.
 4. O layout deve ser responsivo.
 5. Os sintomas tem que ser selecionados com botões que mudam de cor de acordo quando selecionados.
 6. A modal deve está em uma template separada.

### US24 - Selecionar sintomas dos pacientes com idade acima de 10 anos - Administrador ou Atendente

Eu, como administrador ou atendente, desejo selecionar os sintomas para que possa realizar a classificação do paciente com idade acima de 10 anos.

Critérios de Aceitação:
 1. Clicar no nome do paciente para abrir a modal de classificação.
 2. A classificação tem quer ser feita em uma tela modal.
 3. O layout tem que estar de acordo com o estipulado.
 4. O layout deve ser responsivo.
 5. Os sintomas tem que ser selecionados com botões que mudam de cor de acordo quando selecionados.
 6. A modal deve está em uma template separada.

### US27 - Implementar machine learning (2 meses a 3 anos)- Atendente ou Administrador

Eu, como atendente ou administrador, desejo ter uma classificação (2 meses a 3 anos) baseada no machine learning para me auxiliar na decisão da classificação.

Critérios de Aceitação:
 1. Transformar os dados em CSV e incorporar no projeto.
 2. O algoritmo tem que selecionar os dados na tabela de acordo com a faixa etária.
 3. Deve retornar a classificação do paciente de acordo com a faixa etária selecionada.
 4. Modularizar para melhorar reutilização do código.

### US28 - Implementar machine learning (3 anos a 10 anos)- Atendente ou Administrador

Eu, como atendente ou administrador, desejo ter uma classificação (3 anos a 10 anos) baseada no machine learning para me auxiliar na decisão da classificação.

Critérios de Aceitação:
 1. Transformar os dados em CSV e incorporar no projeto.
 2. O algoritmo tem que selecionar os dados na tabela de acordo com a faixa etária.
 3. Deve retornar a classificação do paciente de acordo com a faixa etária selecionada.

### US29 - Implementar machine learning (acima de 10 anos)- Atendente ou Administrador

Eu, como atendente ou administrador, desejo ter uma classificação (acima 10 anos) baseada no machine learning para me auxiliar na decisão da classificação.

Critérios de Aceitação:
 1. Transformar os dados em CSV e incorporar no projeto.
 2. O algoritmo tem que selecionar os dados na tabela de acordo com a faixa etária.
 3. Deve retornar a classificação do paciente de acordo com a faixa etária selecionada.

### US34 - Refatorar o layout da lista de pacientes não classificados

Eu, como atendente ou recepcionista ou administrador, desejo um novo layout da lista de pacientes para que ele seja mais intuitivo.

Critérios de Aceitação:
 1. Deve está de acordo com o protótipo.
 2. Botões de ações devem estar na mesma coluna.
 3. Deve está no formato dia/mes/ano.

### US35 - Refatorar landing page

Eu, como atende, recepcionista ou administrador desejo que a landing page tenha um links com informações adicionais, para que eu possa ter maiores detalhes do produto.

Critérios de Aceitação:
 1. Adicionar links.
 2. Adicionar conteúdo adicionais dos links com scrool.

### US37 - Refatorar Cadastro de Usuário - Atendente ou Recepcionista ou Administrador

Eu, como atendente ou recepcionista ou administrador, desejo que o cadastro de usuário seja feito de acordo com o estipulado para melhorar o layout do site.

Critérios de Aceitação:
 1. Layout de acordo com o "protótipo" definido.
 2. Validação de campos (mascaras).
 3. Testes unitários.

## 4 - Pareamento

![quadro](https://i.imgur.com/PtgTFHi.png)

![quadro 2](https://i.imgur.com/xLVZh7o.png)

