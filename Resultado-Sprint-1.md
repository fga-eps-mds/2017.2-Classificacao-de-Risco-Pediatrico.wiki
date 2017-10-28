## Período

**Data de Início**: 08 de Outubro de 2017

**Data de Término**: 14 de Outubro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 72 pontos de história

**Pontos Engregues**: 47 pontos

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|US02|Excluir usuário|8 pontos|Parcialmente entregue|
|US03|Cadastro de paciente|5 pontos|**Finalizada**|
|US04|Editar cadastro de paciente|8 pontos|Parcialmente entregue|
|US05|Adicionar a fila|3 ponto|Parcialmente entregue|
|US06|Selecionar o paciente a ser classificado|3 pontos|Parcialmente entregue|
|US07|Visualizar cadastro de paciente|3 pontos|Parcialmente entregue|
|TS03|Separar login|21 pontos|**Finalizada**|
|TS04|Adicionar dependências de machine learning|13 pontos|**Finalizada**|
|TS05|Implementar machine learning|5 pontos|**Finalizada**|
|TS06|Retirar MultiModelFormView|3 pontos|**Finalizada**|

### 1.2. Burndown

![Burndown](images/sprint_0/Burndown 0.png)

### 1.3. Velocity

Sprint 0 = 9. 

Sprint 1 = 47. 

Dessa forma, considerando a média das sprints, o velocity da equipe é (9 + 47 ) / 2 = **28**.

### 1.4. Quadros

#### 1.4.1. Conhecimento

![Conhecimento0](images/sprint_1/conhecimento_s1.png)

#### 1.4.2. Pareamento

![Pareamento0](images/sprint_1/pareamento_s1.png)

### 1.5. Métricas

#### 1.5.1. Cobertura de testes

![coveralls](images/sprint_1/coveralls.png)

![coveralls_files](images/sprint_1/coveralls_files.png)

* A cobertura de testes ainda não se encontra em um valor aceitável para a segunda release, que é de pelo menos 90%. Considerando o fato de que a equipe ainda não está adaptada à realização de testes, este resultado é compreensível. Observando esta métrica, somado à quantidade de histórias não aceitas por falta de testes, fica claro que esta será uma das preocupações da equipe. Como medida de controle, será discutida a necessidade de manter histórias específicas para a realização de testes.

#### 1.5.2. Duplicidade de Código

![duplicity_s1_1](images/sprint_1/duplicity_s1_1.png)
![duplicity_s1_2](images/sprint_1/duplicity_s1_2.png)
![duplicity_s1_3](images/sprint_1/duplicity_s1_3.png)
![duplicity_s1_4](images/sprint_1/duplicity_s1_4.png)
![duplicity_s1_5](images/sprint_1/duplicity_s1_5.png)

* O Code Climate apontou alguns arquivos onde foram encontrados códigos similares (duplicados), ao analisarmos individualmente, percebe-se que as duplicidades estão nas linhas de fomulários do Django, portanto,  tratar tal similaridade não será prioridade da equipe no momento.

#### 1.5.3. Complexidade Ciclomátrica

![Complexidade](images/sprint_1/radon_cc_models_s1.png)
![Complexidade](images/sprint_1/radon_cc_views_s1.png)
![Complexidade](images/sprint_1/radon_cc_tests_s1.png)

* Os indicadores de Complexidade continuam satisfatórios. No início da Sprint 0, todos os métodos se encontravam com o Rank A. Ao final, apenas o método login_view recebeu o Rank B. De acordo com o Plano de Qualidade, este Rank é considerado de baixo risco e apenas a partir do Rank C, será necessária realização da refatoração.

#### 1.5.4. Densidade de Comentários

![Radon-Raw0_1](images/sprint_0/Radon-Raw0_1.jpg)
![Radon-Raw0](images/sprint_0/Radon-Raw0.jpg)

* Densidade de comentários para a models.py, 9%, pode ser considerada ainda não está no valor ideal, que seria de 10%, porém, existem um progresso claro, já que, no início da Sprint, este valor era de 0%. Já a views.py, que já tinha 11% de comentários, subiu ainda mais, obtendo  23%.


#### 1.5.5. Violações à Folha de Estilo

![flake8_0](images/sprint_0/flake8_0.jpg)

* A figura acima mostra o comando do flake8 sendo executado no Travis. Seu retorno foi '0', o que significa que a build não encontrou violações à folha de estilo. Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.

## 2. Retrospectiva

### 2.1. Pontos Positivos

* Domínio maior de testes
* Maior aprendizado em Django

### 2.2. Pontos Negativos

* Produtividade não está ideal
* Tempo perdido com erros bobos
* Começar tarde
* Falta de comunicação
* Planejamento da sprint

### 2.3. A melhorar
* Branch provisória para colocar todo o trabalho feito da sprint q não for pra devel
* Evidenciar na wiki
* Atualização da EVM