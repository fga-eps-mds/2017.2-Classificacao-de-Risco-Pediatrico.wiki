## Período

**Data de Início**: 08 de Outubro de 2017

**Data de Término**: 14 de Outubro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 30 pontos de história

**Pontos Engregues**: 47 pontos

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|US03|Cadastro de paciente|5 pontos|**Finalizada**|
|US05|Adicionar a fila|3 ponto|Parcialmente entregue|
|US06|Selecionar o paciente a ser classificado|3 pontos|Parcialmente entregue|
|US07|Visualizar cadastro de paciente|3 pontos|Parcialmente entregue|
|TS03|Separar login|21 pontos|**Finalizada**|
|TS04|Adicionar dependências de machine learning|13 pontos|**Finalizada**|
|TS05|Implementar machine learning|5 pontos|**Finalizada**|
|TS06|Retirar MultiModelFormView|3 pontos|**Finalizada**|

### 1.2. Burndown

![Burndown](images/sprint_1/burn1.png)

### 1.3. Velocity

![Velocity](images/sprint_1/velocity1.png)
![Legenda velocity](images/velocity_sub.png)

### 1.4. EVM

![EVM1](images/sprint_1/EVMs1a.png)

![EVM2](images/sprint_1/EVMs1b.png)

### 1.5. Quadros

#### 1.5.1. Conhecimento

![Conhecimento0](images/sprint_1/conhecimento_s1.png)

#### 1.5.2. Pareamento

![Pareamento0](images/sprint_1/pareamento_s1.png)

### 1.6. Métricas

#### 1.6.1. Cobertura de testes

![coveralls](images/sprint_1/coveralls.png)

![coveralls_files](images/sprint_1/coveralls_files.png)

* <p align = "justify"> A cobertura de testes ainda não se encontra em um valor aceitável para a segunda release, que é de pelo menos 90%. Entretanto a equipe se empenhou bastante em melhorar o conhecimento nessa área. Isso se reflete no aumento considerável na cobertura de testes.

#### 1.6.2. Duplicidade de Código

![duplicity_s1_1](images/sprint_1/duplicity_s1_1.png)
![duplicity_s1_2](images/sprint_1/duplicity_s1_2.png)
![duplicity_s1_3](images/sprint_1/duplicity_s1_3.png)
![duplicity_s1_4](images/sprint_1/duplicity_s1_4.png)
![duplicity_s1_5](images/sprint_1/duplicity_s1_5.png)

* <p align = "justify"> O Code Climate apontou alguns arquivos onde foram encontrados códigos similares (duplicados). O aumento de duplicidade indica que é necessária uma refatoração em alguns trechos de código do projeto.

#### 1.6.3. Complexidade Ciclomátrica

![Complexidade](images/sprint_1/radon_cc_models_s1.png)
![Complexidade](images/sprint_1/radon_cc_views_s1.png)
![Complexidade](images/sprint_1/radon_cc_tests_s1.png)

* <p align = "justify"> Os indicadores de Complexidade continuam satisfatórios. No início da Sprint 0, todos os métodos se encontravam com o Rank A. Ao final, apenas o método login_view recebeu o Rank B. De acordo com o Plano de Qualidade, este Rank é considerado de baixo risco e apenas a partir do Rank C, será necessária realização da refatoração.

#### 1.6.4. Densidade de Comentários

![Comentários](images/sprint_1/radon_raw_models_s1.png)
![Comentários](images/sprint_1/radon_raw_views_s1.png)

* <p align = "justify"> A densidade de comentários tanto da models.py quanto da views.py caiu. A models.py se encontra abaixo do valor ideal de 9%. Já a views.py ainda se encontra em um valor ideal apesar da queda.


#### 1.6.5. Violações à Folha de Estilo

* <p align = "justify"> Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.

## 2. Retrospectiva

### 2.1. Pontos Positivos

* Domínio maior de testes
* Maior aprendizado em Django

### 2.2. Pontos Negativos

* Produtividade não está ideal.
* Tempo perdido com erros bobos.
* Começar tarde.
* Falta de comunicação.
* Planejamento da sprint.

### 2.3. A melhorar
* Branch provisória para colocar todo o trabalho feito da sprint que não for pra devel.
* Evidenciar na wiki e no GitHub os resultados da equipe.
* Atualização da EVM.
