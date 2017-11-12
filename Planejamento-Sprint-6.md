## Período

**Data de Início**: 12 de Novembro de 2017

**Data de Término**: 19 de Novembro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 61 pontos de história

**Débito**: 21 pontos de história

## 1 - Papéis

|Papel|Membros|
|:---:|:----:|
|Scrum Master|Bruno Dantas|
|Product Owner|João Vitor|
|Developers| **GPP:** Anderson Silva, Jhonatan Alves, Marcelo Cristiano, Marco Kuroiva e Thiago Lima. <br>**MDS:** Lucas Oliveira, Martha Dantas, Paulo Vitor, Victor Gomide, Diego Resende|

## 2 - Backlog da Sprint

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US23|Selecionar sintomas dos pacientes com idade entre 3 anos a 10 anos|3 pontos|
|US28|Implementar machine learning (3 anos a 10 anos)|5 pontos|
|TS11|Configurar ambiente para deploy automático|8 pontos|
|TS12|Deploy contínuo|8 pontos|
|TS13|Integrar fontend e backend do machine learning|13 pontos|
|TS14|Refatorar método de Cadastro|13 pontos|
|TS15|Refatorar código para seguir a folha de estilo|3 pontos|
|TS16|Refatorar machine learning|8 pontos|

**Total : 61 pontos**

## 3 - Débito Acumulado

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US36|Refatorar Cadastro de Paciente|8 pontos|
|TS02|Testar Views|8 pontos|
|TS10|Configurar testes funcionais|5 pontos|

**Total : 21 pontos**

## 4 - Detalhamento das Histórias


### US23 - Selecionar sintomas dos pacientes com idade entre 3 anos a 10 anos

Eu, como administrador ou atendente, desejo selecionar os sintomas para que possa realizar a classificação do paciente com idade entre 3 anos a 10 anos.

Critérios de Aceitação:
1. Clicar no nome do paciente para abrir a modal de classificação.
1. A classificação tem quer ser feita em uma tela modal.
1. O layout tem que estar de acordo com o estipulado.
1. O layout deve ser responsivo.
1. Os sintomas tem que ser selecionados com botões que mudam de cor de acordo quando selecionados.
1. A modal deve está em uma template separada.

### US28 - Implementar machine learning (3 anos a 10 anos)

Eu, como atendente ou administrador, desejo ter uma classificação (3 anos a 10 anos) baseada no machine learning para me auxiliar na decisão da classificação.

Critérios de Aceitação:
1. Transformar os dados em CSV e incorporar no projeto.
1. O algoritmo tem que selecionar os dados na tabela de acordo com a faixa etária.
1. Deve retornar a classificação do paciente de acordo com a faixa etária selecionada.


### TS11 - Configurar ambiente para deploy automático

Eu, como desenvolvedor, desejo configurar o ambiente para poder realizar o deploy contínuo.

Critérios de Aceitação:
1. Selecionar o banco correto de acordo com o ambiente.


### TS12 - Deploy contínuo

Eu, como desenvolvedor, desejo implementar o deploy contínuo do projeto para manter a versão em produção sempre atualizada.


Critérios de Aceitação:
1. Criar ambiente de homologação e de produção.
1. Fazer deploy no heroku quando o Pull Request for aceito.


### TS13 - Integrar fontend e backend do machine learning

Eu, como desenvolvedor, quero integrar o backend com o frontend para receber a classificação indicada pelo machine learing.


Critérios de Aceitação:
1. Deve indicar a resposta calculada pelo machine learning dentro de uma modal.
1. O atendente deve indicar se concorda ou não com o resultado.
1. Atualizar tag de classificação caso concorde.


### TS14 - Refatorar método de Cadastro

Eu, como desenvolvedor, desejo refatorar os métodos de cadastro para melhorar a manutenção do código e arquitetura do projeto.


Critérios de Aceitação:
1. Retirar duplicidade dos métodos sign_up_profile e register_patient.
1. Retirar duplicidade dos métodos staff_remove e patient_remove.
1. Retirar duplicidade dos métodos test_has_perm e test_has_module_perms.
1. Refatorar profile_data e patient_data dos tests.py.
1. Testes unitários.


### TS15 - Refatorar código para seguir a folha de estilo

Eu, como desenvolvedor, desejo refatorar o código para seguir a folha de estilo.


Critérios de Aceitação:
1. Refatorar todas as issues de lint do code climate.


### TS16 - Refatorar machine learning

Eu, como desenvolvedor, desejo refatorar os métodos de machine learning para melhorar a manutenção do código e arquitetura do projeto.


Critérios de Aceitação:
1. Refatorar métodos home, trigger_ml.
1. Refatorar arquivo ml_classifier.py.
1. Refatorar Risk_rating.html.
1. Realizar testes unitários.


## 4 - Pareamento

![conhecimento](https://user-images.githubusercontent.com/22121504/32703827-979db752-c7e2-11e7-9422-59d1245273e9.PNG)

![pareamento](https://user-images.githubusercontent.com/22121504/32703826-94a74db0-c7e2-11e7-82e2-9866b4fda712.PNG)

