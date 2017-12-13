## Período

**Data de Início**: 02 de Novembro de 2017

**Data de Término**: 09 de Dezembro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 39 pontos

**Pontos Entregues**: 31 pontos

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|US09|Gerar gráficos de classificações - Atendente ou Administrador|13 pontos|**Finalizada**|
|US16|Responsividade - Atendente ou Administrador|8 pontos|Não entregue|
|US18|Filtrar visualização de histórico de funcionário - Administrador|5 pontos|Não entregue|
|TS22|Refatorar Machine Learning para uso do banco de dados|13 pontos|Não entregue|
|US11|Gerar gráfico de sintomas|13 pontos|**Finalizada**|
|TS17|Feedback sobre a classificação|5 pontos|Não entregue|
|US39|Refatorar fila de Pacientes - Atendente ou Administrador|8 pontos|Não entregue|
|TS18|Realizar testes funcionais das classificações|8 pontos|Não entregue|
|US19|Filtrar visualização de histórico por paciente|5 pontos|**Adiantada**|

### 1.2. Burndown


### 1.3. Velocity

Sprint 0 = 9.

Sprint 1 = 47.

Sprint 2 = 34.

Sprint 3 = 34.

Sprint 4 = 55.

Sprint 5 = 53.

Sprint 6 = 48.

Sprint 7 = 27.

Sprint 8 = 34.

Sprint 9 = 31.

Dessa forma, considerando a média das sprints, o velocity da equipe é (9 + 47 + 34 + 34 + 55 + 53 + 48 + 27 + 34 + 31) / 10 = 37.1


### 1.4. EVM

![EVM1](images/sprint_9/EVMs9a.png)

![EVM2](images/sprint_9/EVMs9b.png)

### 1.5. Métricas

#### 1.5.1. Cobertura de testes

![Cobertura de Testes](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_9/testes_s9.png)

* A cobertura de testes subiu significativamente para 97%, atendendo o mínimo exigido pela matéria que é 90%.

#### 1.5.2. Duplicidade de Código

[Relatório de Duplicidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_9/duplicidade_s9.png)

* O code climate acusou 20 issues de duplicidade de código, o número se manteve como da última sprint.

#### 1.5.3. Complexidade Ciclomática

![Complexidade Ciclomática 1](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_9/complexidade1_s9.png)

![Complexidade Ciclomática 2](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_9/complexidade2_s9.png)

![Complexidade Ciclomática 3](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_9/complexidade3_s9.png)

* Oito métodos não estão classificados como rank A e a equipe considera preocupante apenas métodos a partir do rank C.

#### 1.5.4. Densidade de Comentários

![Densidade de Comentários 1](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_9/comentarios1_s9.png)

![Densidade de Comentários 2](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_9/comentarios2_s9.png)

![Densidade de Comentários 3](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_9/comentarios3_s9.png)

![Densidade de Comentários 4](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_9/comentarios4_s9.png)

* A densidade de comentário deu uma leve aumentada, mas ainda não está no nível ideal.

#### 1.5.5. Violações à Folha de Estilo

* Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.


## 2. Retrospectiva

### 2.1. Pontos Positivos

* Maior conhecimento em testes unitários
* Maior conhecimento em testes funcionais
* Maior conhecimento em HTML
* Maior aprendizado em Python

### 2.2. Pontos Negativos

* Histórias não bem definidas (critérios dinâmicos)
* Validação tardia com o médico sobre os tipos de gráficos
* Começar a fazer as histórias tarde
* Falta de tempo
* Dados fornecidos pelo cliente confusos, e não atendia bem as necessidades
* Sprint mal planejada

### 2.3. A melhorar

* Não trabalhar mais com critérios dinâmicos
* Pensar na validação com o cliente antes de começar a história
* Iniciar a história mais cedo, mesmo que sozinho
* Insistir mais nas validações com o cliente
* Planejar melhor a Sprint pensando principalmente nas prioridades
