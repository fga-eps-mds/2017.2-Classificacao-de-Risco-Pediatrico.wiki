## Período

**Data de Início**: 9 de Dezembro de 2017

**Data de Término**: 14 de Dezembro de 2017

**Duração**: 5 dias

**Pontos Planejados**: 18 pontos de história

**Débito**: 47 pontos de história

## 1 - Papéis

|Papel|Membros|
|:---:|:----:|
|Scrum Master|Marco Kuroiva|
|Product Owner|Jhonatan Alves|
|Developers| **GPP:** Anderson Silva, Marcelo Cristiano e Thiago Lima. <br>**MDS:** Bruno Dantas, João Vitor, Lucas Oliveira, Martha Dantas, Paulo Vitor, Victor Gomide, Diego Resende|

## 2 - Backlog da Sprint

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|TS23|Corrigir Layout|5 pontos|
|US13|Filtrar Estatísticas Pessoais|13 pontos|


**Total : 18 pontos**

## 3 - Débito Acumulado

|ID |Nome|Pontuação|
|:-:|:--:|:-------:|
|US16|Responsividade - Atendente ou Administrador|8 pontos|
|US18|Filtrar visualização de histórico de funcionário - Administrador|5 pontos|
|TS22|Refatorar Machine Learning para uso do banco de dados|13 pontos|
|TS17|Feedback sobre a classificação|5 pontos|
|US39|Refatorar fila de Pacientes - Atendente ou Administrador|8 pontos|
|TS18|Realizar testes funcionais das classificações|8 pontos|

**Total : 47 pontos**

## 4 - Detalhamento das Histórias


### TS23 - Corrigir Layout

<p align = "justify"> Eu, como desenvolvedor, desejo realizar correções no layout para padronizar e aprimorar o visual da aplicação.

Critérios de Aceitação:

- [ ] Corrigir erros de ortografia;
- [ ] Modificar o termo "ID" para "Matrícula" (mais intuitivo);
- [ ] Inserir mais um campo "CEP" no cadastro e edição de usuário;
- [ ] BUG: Pacientes cadastrados apenas com faixa etária não podem ser editados sem que outros campos sejam preenchidos;
- [ ] BUG: Pacientes não podem ser cadastrados quando seus nomes ou nomes de seus pais/responsáveis possuem acentos;
- [ ] Modificar ícone de "Remover Paciente" para uma lixeira, ao invés de um bloqueio;
- [ ] Mostrar nome do paciente ao tentar deletá-lo, ao invés do número do registro;
- [ ] Mostrar mensagem alertando o usuário que, quando ele força a classificação e pressiona "Salvar" sem selecionar a classificação desejada, a classificação do paciente torna-se "Não classificado";
- [ ] Modificar caixas de seleção de faixa etária para algo mais simples, sem efeitos de sombra e que se encaixe mais no padrão do site;


### US13 - Filtrar estatísticas pessoais - Atendente

<p align = "justify"> Eu, como atendente, desejo filtrar dados dos atendimentos que realizei para gerar um gráfico específico.

Critérios de Aceitação:

- [ ] Criar link para "Minhas estatísticas" na sidebar;
- [ ] Ter opções para escolher a faixa etária;
- [ ] Mostrar um gráfico com dados de somente as classificações relacionadas por mim na faixa etária escolhida, com os filtros de tempo, como nos outros gráficos;
- [ ] Testes unitários;


## 5 - Pareamento

![quadro]()

![quadro 2]()
