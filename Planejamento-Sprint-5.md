## Período

**Data de Início**: 06 de Novembro de 2017

**Data de Término**: 12 de Novembro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 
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

|US22|
|US27|

|US24|
|US29|

|US23|
|US28|

|US34|Refatorar Layout da Lista de Pacientes Não Classificados|5 pontos|
|US35|Refatorar Landing Page||
|US37|Refatorar Cadastro de Usuário|8 pontos|

**Total : 68 pontos**

## 3 - Débito Acumulado

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|TS02|Testar Views|8 pontos|
|TS10|Configurar testes funcionais|5 pontos|

**Total : 13 pontos**

## 4 - Detalhamento das Histórias


### US21 - Selecionar sintomas dos pacientes com idade entre 29 a 2 meses

Eu, como administrador ou atendente, desejo selecionar os sintomas para que possa realizar a classificação do paciente com idade entre 29 dias a 2 meses.

Critérios de Aceitação:
1. A classificação tem quer ser feita em uma tela modal.
1. O layout deve ser responsivo.
1. Os sintomas exibidos devem ser compatíveis com a faixa etária do paciente selecionado.
1. Os sintomas devem ser selecionados com botões que mudam de cor de acordo quando selecionados.


### US26 - Implementar machine learning (29 dias a 2 meses)

Eu, como atendente ou administrador, desejo ter uma classificação (29 dias a 2 meses) baseada no machine learning para me auxiliar na decisão da classificação.

Critérios de Aceitação:
1. Transformar os dados em CSV e incorporar no projeto.
1. O algoritmo tem que selecionar os dados na tabela de acordo com a faixa etária.

### US30 - Refatorar Login

Eu, como atendente ou recepcionista ou administrador, desejo ter uma nova tela de login para acessar o sistema.


Critérios de Aceitação:
1. Layout de acordo com o "protótipo" definido.


### US31 - Criar Landing Page

Eu, como atendente ou recepcionista ou administrador, desejo acessar a landing page para ter acesso as informações do site.


Critérios de Aceitação:
1. Layout deve estar de acordo com o "protótipo" definido.
1. A navbar deve ser translucida quando maximizado.
1. A navbar deve ser opaca quando não estiver maximizado.
1. As opções da navbar devem ser apresentadas como menu sanduíche quando não estiver maximizada.
1. Informações sobre o site. É preciso validar as informações necessárias com o cliente.


### US32 - Implementar Sidebar

Eu, como atendente ou recepcionista ou administrador, desejo ter acesso a uma sidebar para acessar o conteúdo do site.


Critérios de Aceitação:
1. Frontend precisa está de acordo com o protótipo.
1. Permitir que o usuário navegue por todas as funcionalidades (links dentro da dropdown).
1. Deve conter a logo e ela de ser responsiva (não cortar na visualização).
1. Colocar a mensagem de boas vindas, com nome do usuário.
1. Deve conter Logout de usuário


### US36 - Refatorar Cadastro

Eu, como atendente ou recepcionista ou administrador, desejo que o cadastro de pacientes seja feito de acordo com o estipulado para melhorar o layout do site.


Critérios de Aceitação:
1. Cadastro sem campos obrigatórios a não ser nascimento.
1. Layout de acordo com o "protótipo" definido. Validação de campos (mascaras).
1. Cadastro rápido. Implementar o cadastro de paciente só com a faixa etária.
1. Quando for cadastro completo, não tem campo de faixa etária. Isso virá automaticamente pelo campo de data de nascimento.
1. Testes unitários.


### TS13 - Integrar fontend e backend do machine learning

Eu, como desenvolvedor, quero integrar o backend com o frontend para receber a classificação indicada pelo machine learing.


Critérios de Aceitação:
1. Deve indicar a resposta calculada pelo machine learning dentro de uma modal.
1. O atendente deve indicar se concorda ou não com o resultado.
1. Atualizar tag de classificação caso concorde.

## 4 - Pareamento

![quadro](https://i.imgur.com/PtgTFHi.png)

![quadro 2](https://i.imgur.com/xLVZh7o.png)

