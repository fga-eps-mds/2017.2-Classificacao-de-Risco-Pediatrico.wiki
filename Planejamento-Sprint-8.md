## Período

**Data de Início**: 25 de Novembro de 2017

**Data de Término**: 02 de Dezembro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 31 pontos de história

**Débito**: 24 pontos de história

## 1 - Papéis

|Papel|Membros|
|:---:|:----:|
|Scrum Master|Paulo Victor|
|Product Owner|Victor Gomide|
|Developers| **GPP:** Anderson Silva, Jhonatan Alves, Marcelo Cristiano, Marco Kuroiva e Thiago Lima. <br>**MDS:** Bruno Dantas, Diego Resende, Lucas Oliveira, Martha Dantas, João Vitor|

## 2 - Backlog da Sprint

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US17|Visualizar histórico - Atendente|5 pontos|
|US20|Feedback sobre a classificação|5 pontos|
|US22|Alimentar machine learning|13 pontos|
|TS19|Traduzir mensagens de erro|8 pontos|

**Total : 31 pontos**

## 3 - Débito Acumulado

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US11|Gerar gráfico de sintomas|13 pontos|
|US39|Refatorar fila de Pacientes - Atendente ou Administrador|8 pontos|
|TS17|Realizar testes funcionais dos cadastros|8 pontos|
|TS18|Realizar testes funcionais das classificações|13 pontos|

**Total : 42 pontos**

## 4 - Detalhamento das Histórias


### US11 - Gerar gráfico de sintomas

Eu, como atendente ou administrador, desejo gerar um gráfico dos sintomas no período escolhido, para que eu possa fazer a análise dos dados.

**Critérios de aceitação**

- [ ] Mostrar gráfico (em formato de pizza) de sintomas por faixa etária
- [ ] Filtrar por período de tempo padrão (1 mês)
- [ ] Filtrar por período de tempo geral (desde o início) 

### TS17 - Realizar testes funcionais dos cadastros

Eu, como desenvolvedor, desejo realizar os testes funcionais dos cadastros, para garantir o devido funcionamento da aplicação

**Critérios de Aceitação**

- [ ] Deve implementar todos os steps, do fluxo principal, do cadastro de atendente, recepcionista e pacientes.
- [ ] Deve implementar todos os steps, dos fluxos alternativos do cadastro de atendente, recepcionista e pacientes.
- [ ] Deve implementar as features de todos os steps do cadastro de atendente, recepcionista e pacientes.


### TS13 - Integrar fontend e backend do machine learning

Eu, como desenvolvedor, quero integrar o backend com o frontend para receber a classificação indicada pelo machine learing.

**Critérios de Aceitação**
- [ ]  Deve indicar a resposta calculada pelo machine learning dentro de uma modal.
- [ ]  O atendente deve indicar se concorda ou não com o resultado.
- [ ]  Atualizar tag de classificação caso concorde.


### TS20 - Refatorar edição de paciente

Eu, como desenvolvedor, desejo refatorar a edição de paciente, para atualizar os campos.

**Critérios de Aceitação**

- [ ] A página de edição deve possuir todos os campos do formulário de paciente.


### TS21 - Reordenar lista de pacientes

Eu como desenvolvedor desejo refatorar a ordenação dos pacientes para definir a prioridade de atendimento.

**Critérios de aceitação**

- [ ] Os pacientes devem estar ordenados na seguinte ordem de prioridade: não classificados, atendimento imediato, atendimento hospitalar, atendimento ambulatorial e atendimento eletivo.
- [ ] Dentro de cada tipo de classificação a ordem deve ser a de chegada.
- [ ] A classificação não pode ser forçada.
- [ ] Subir na lista.
- [ ] A ordenação deve ser fixa.


### TS18 - Realiza testes funcionais das classificações

Eu, como desenvolvedor, desejo realizar os testes funcionais das classificações, para garantir o devido funcionamento da aplicação

**Critérios de Aceitação**

- [ ] Deve implementar todos os steps, do fluxo principal, da classificação.
- [ ] Deve implementar todos os steps, dos fluxos alternativos da classificação.
- [ ] Deve implementar as features de todos os steps da classificação.

## 4 - Pareamento

![pareamento_sprint_08]


![quadro_de_conhecimento_sprint_08]
