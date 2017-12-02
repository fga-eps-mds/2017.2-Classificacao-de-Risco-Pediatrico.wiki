## Período

**Data de Início**: 25 de Novembro de 2017

**Data de Término**: 02 de Dezembro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 31 pontos de história

**Débito**: 42 pontos de história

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
|US20|Feedback sobre a classificação - Administrador ou Atendente|5 pontos|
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


### US17 - Visualizar histórico - Atendente

Eu, como atendente, desejo acessar o meu histórico para visualizar os atendimentos realizados por mim.

**Critérios de aceitação**

- [ ] Criar opções para o histórico pessoal na sidebar.
- [ ] Criar template para histórico pessoal.
- [ ] Template deve ser responsivo.
- [ ] Ordenar pela data de classificação mais recente. 


### US20 - Feedback sobre a classificação - Administrador ou Atendente

Eu, como administrador ou atendente, desejo dar um feedback sobre a classificação feita para que possa ser gerado um relatório.

**Critérios de Aceitação**

- [ ] Campo de comentário desse ser obrigatório em caso de classificação forçada.
- [ ] Refatorar Layout para ficar de acordo com o prótotipo.


### US22 - Alimentar machine learning

Eu, como usuário, desejo inserir dados no machine learning, para acelerar o processo de aprendizado de máquina.

**Critérios de Aceitação**

- [ ] Criar model dos sintomas.
- [ ] Inserir opção de alimentar machine learning na sidebar.
- [ ] Criar template para alimentação para alimentação do machine learning.
- [ ] Apresentar opções de faixas etárias para o usuário realizar o treinamento.
- [ ] Abrir a modal com os sintomas da faixa etária selecionada.
- [ ] Modal possuir opção de classificação.
- [ ] Testes unitários.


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
