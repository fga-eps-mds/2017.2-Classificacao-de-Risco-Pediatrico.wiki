## Período

**Data de Início**: 25 de Novembro de 2017

**Data de Término**: 02 de Dezembro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 31 pontos

**Pontos Entregues**: 34 pontos

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|US17|Visualizar histórico - Atendente|5 pontos|**Finalizada**|
|US20|Feedback sobre a classificação - Administrador ou Atendente|5 pontos|Não entregue|
|US22|Alimentar machine learning|13 pontos|**Finalizada**|
|TS19|Traduzir mensagens de erro|8 pontos|**Finalizada**|
|US11|Gerar gráfico de sintomas|13 pontos|Não entregue|
|US39|Refatorar fila de Pacientes - Atendente ou Administrador|8 pontos|Não entregue|
|TS17|Realizar testes funcionais dos cadastros|8 pontos|**Finalizada**|
|TS18|Realizar testes funcionais das classificações|13 pontos|Não entregue|

### 1.2. Burndown

![Burndown](images/sprint_8/burn8.png)

### 1.3. Velocity

![Velocity](images/sprint_8/velocity8.png)
![Legenda velocity](images/velocity_sub.png)


### 1.4. EVM

![EVM1](images/sprint_8/EVMs8a.png)

![EVM2](images/sprint_8/EVMs8b.png)


### 1.5. Métricas

#### 1.5.1. Cobertura de testes

![testes](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_8/testes_s8.png)

* <p align = "justify"> A cobertura de testes se manteve em 93%, ainda suprindo o mínimo exigido pela matéria que é 90%.

#### 1.5.2. Duplicidade de Código

[Relatório de Duplicidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_8/duplicidade_s8.png)

* <p align = "justify"> O code climate acusou 20 issues de duplicidade de código, o número se manteve como da última sprint.

#### 1.5.3. Complexidade Ciclomática

![complexidade1](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_8/complexidade1_s8.png)

![complexidade2](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_8/complexidade2_s8.png)

![complexidade3](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_8/complexidade3_s8.png)

* <p align = "justify"> Apenas dois métodos não estão classificados como rank A e a equipe considera preocupante apenas métodos a partir do rank C.

#### 1.5.4. Densidade de Comentários

![comentarios1](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_8/comentarios1_s8.png)

![comentarios2](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_8/comentarios2_s8.png)

![comentarios3](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_8/comentarios3_s8.png)

![comentarios4](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/images/sprint_8/comentarios4_s8.png)

* <p align = "justify"> A densidade de comentário veio abaixando, mas ainda está em níveis aceitáveis.

#### 1.5.5. Violações à Folha de Estilo

* <p align = "justify"> Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.


## 2. Retrospectiva

### 2.1. Pontos Positivos

* Aprendizado em testes funcionais.
* Lógica compreendida rapidamente.

### 2.2. Pontos Negativos

* Critérios mal especificados.
* Falta de ousadia para codar.
* Baixa disponibilidade da equipe em geral por provas.
* Má distribuição dos pontos.
* Falta de pareamento
* Implementação difícil
* Falta de conhecimento em JS e Python

### 2.3. A melhorar

* Especificar melhor os critérios de aceitação.
* Distribuir melhor os pontos nas histórias.
* "Ousar" mais na elaboração do código.
* Parear eficientemente.
* Buscar conhecimento pesquisar mais sobre as linguagens que tem dificuldade.
* Métricas do Code Climate (qualidade de código).
