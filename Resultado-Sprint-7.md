## Período

**Data de Início**: 18 de Novembro de 2017

**Data de Término**: 25 de Novembro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 50 pontos

**Pontos Entregues**: 27 pontos

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|US11|Gerar gráfico de sintomas|13 pontos|Não entregue|
|TS17|Realizar testes funcionais dos cadastros|8 pontos|Não entregue|
|TS20|Refatorar edição de paciente|3 pontos|**Finalizada**|
|TS21|Reordernar lista de pacientes|13 pontos|**Finalizada**|
|TS18|Realizar testes funcionais das classificações|13 pontos|Não entregue|
|US39|Refatorar fila de Pacientes|3 pontos|**Finalizada**|
|TS02|Teste View|8 pontos|**Finalizada**|
|TS13|Integrar frontend e backend do machine learning|13 pontos|Parcialmente entregue|
### 1.2. Burndown

### 1.3. Velocity

Sprint 0 = 9.

Sprint 1 = 47.

Sprint 2 = 34.

Sprint 3 = 34.

Sprint 4 = 55.

Sprint 5 = 53.

Sprint 6 = 48.

Sprint 7 = 27

Dessa forma, considerando a média das sprints, o velocity da equipe é (9 + 47 + 34 + 34 + 55 + 53 + 48 + 27) / 8 = 38.

### 1.4. EVM

![EVM1](images/sprint_7/EVMs7a.png)

![EVM2](images/sprint_7/EVMs7b.png)

### 1.5. Métricas

#### 1.5.1. Cobertura de testes

![coveralls_sprint_7](https://user-images.githubusercontent.com/18130942/33527784-d8ff36ce-d83d-11e7-8a6e-64c967fe14d7.png)

* A cobertura de testes, teve aumento por conta da conclusão da ts02 - Teste View atingindo os 93% de cobertura de testes, atingindo o mínimo de cobertura exigido que é igual a 90%.

#### 1.5.2. Duplicidade de Código

[Relatório de duplicidade](https://user-images.githubusercontent.com/18130942/33527862-f6dc2228-d83e-11e7-9cf0-d327a450156a.png)

* O code climate acusou 20 issues de duplicidade de código, o número aumentou após a refatoração da última sprint.

#### 1.5.3. Complexidade Ciclomática

![cobertura_de_teste_model_risk_rating_sprint_7](https://user-images.githubusercontent.com/18130942/33527821-6b234626-d83e-11e7-9dcc-8321a89ecea0.png)
![cobertura_de_teste_models py_sprint7](https://user-images.githubusercontent.com/18130942/33527823-6b48bb04-d83e-11e7-9881-b3f9a3ab3b20.png)
![cobertura_de_teste_test py_sprint7](https://user-images.githubusercontent.com/18130942/33527824-6b7022a2-d83e-11e7-8b38-09cb622b3bbd.png)
![cobertura_de_teste_tests py 2 _sprint7](https://user-images.githubusercontent.com/18130942/33527825-6b94c04e-d83e-11e7-95b4-3030fb0132fd.png)
![cobertura_de_teste_views py_sprint7](https://user-images.githubusercontent.com/18130942/33527826-6bb908d2-d83e-11e7-99e9-b3d323bcca84.png)

* Apenas dois métodos não estão classificados como rank A e a equipe considera preocupante apenas métodos a partir do rank C.


#### 1.5.4. Densidade de Comentários

![densidade_de_comentario_model py_sprint7](https://user-images.githubusercontent.com/18130942/33527837-88ef34ee-d83e-11e7-8a7d-f1f097f8a2bc.png)

![densidade_de_comentario_tests py_views py_sprint7](https://user-images.githubusercontent.com/18130942/33527838-89192b3c-d83e-11e7-9a20-899b8001834a.png)

* A densidade de comentários continua em níveis muito altos, como nas últimas sprints.


#### 1.5.5. Violações à Folha de Estilo

* Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.


## 2. Retrospectiva

### 2.1. Pontos Positivos

* Aumento no conhecimento em javascript.
* maior participação de outros membros.
* Maior número de dividas técnicas entregues em relação as últimas sprints.
* Cliente satisfeito com produto.

### 2.2. Pontos Negativos

* Produtividade baixa.
* Pouco conhecimento em testes funcionais.
* Baixa disponibilidade da equipe em geral por provas.
* Histórias muito grandes.

### 2.3. A melhorar

* Melhorar planejamento da sprint já que a equipe está com pouca disponibilidade.
* Melhorar pareamento para nivelação de conhecimento.
* Quebra de histórias.
