## Período

**Data de Início**: 29 de Outubro de 2017

**Data de Término**: 04 de Outubro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 68 pontos de história

**Pontos Entregues**: 47 pontos

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|US26|Implementar machine learning (29 dias a 2 meses)|13 pontos|**Finalizada**|
|US21|Selecionar sintomas (29 dias a 2 meses)|8 pontos|**Finalizada**|
|US30|Refatorar Login|5 pontos|**Finalizada**|
|US31|Criar Landing Page|13 pontos|**Finalizada**|
|US36|Refatorar Cadastro|8 pontos|Parcialmente entregue|
|US32|Implementar Sidebar|8 pontos|**Finalizada**|
|TS13|Integrar fontend e backend do machine learning|13 pontos|Parcialmente entregue|

### 1.2. Burndown

![Burndown](https://i.imgur.com/qw4pJR2.png)

### 1.3. Velocity

Sprint 0 = 9.

Sprint 1 = 47.

Sprint 2 = 34.

Sprint 3 = 34.

Sprint 4 = 55.

Dessa forma, considerando a média das sprints, o velocity da equipe é (9 + 47 + 34 + 34 + 55) / 5 = 35,8.

### 1.4. EVM

![EVM1](https://i.imgur.com/RyY6WMS.png)
![EVM2](https://i.imgur.com/5e8sqdv.png)

### 1.5. Métricas

#### 1.5.1. Cobertura de testes

![Coveralls0](https://i.imgur.com/AU3m1x1.png)


* A cobertura de testes além de não estar com os valores esperados ainda caiu. Mas esse declínio foi esperado, pois existiu um combinado entre a equipe de não entregar os testes de machine learning nessa sprint, principalmente por não saber como faze-los.

#### 1.5.2. Duplicidade de Código

[Relatório de duplicidade](https://i.imgur.com/441R8Do.jpg)

* A duplicidade continua nos níveis das sprints anteriores.

#### 1.5.3. Complexidade Ciclomátrica

![Complexidade](https://i.imgur.com/fYrKzjg.png)
![Complexidade](https://i.imgur.com/oLjwxJg.png)
![Complexidade](https://i.imgur.com/EjbgOKH.png)

* Os indicadores de Complexidade continuam satisfatórios. Só existe um método com uma complexidade fora do rank A, e nos só consideramos preocupante a partir do rank C.

#### 1.5.4. Densidade de Comentários

![Radon-Raw0_1](https://i.imgur.com/XVjxYYB.png)
![Radon-Raw0](https://i.imgur.com/B2a50y6.png)

* A densidade de comentários diminuiu a níveis preocupantes, o que vai demandar uma força-tarefa do time para conseguir recuperar os valores outrora atingidos.


#### 1.5.5. Violações à Folha de Estilo

* Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.


## 2. Retrospectiva

### 2.1. Pontos Positivos

* Aumento no aprendizado

### 2.2. Pontos Negativos

* Falta de tempo para parear
* Critérios de aceitação não tão bem definidos
* Ainda existem estórias grandes

### 2.3. A melhorar
* Repontuar as estórias no inicio de cada sprint
* Revisar os critérios de aceitação das estórias no inicio de cada sprint