## Período

**Data de Início**: 22 de Outubro de 2017

**Data de Término**: 28 de Outubro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 26 pontos de história

**Pontos Entregues**: 34 pontos de história

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|US05|Adicionar a fila|3 ponto|**Finalizada**|
|US06|Selecionar o paciente a ser classificado|3 pontos|**Finalizada**|
|US08|Selecionar sintomas dos pacientes com idade entre 0 dias e 28 dias|8 pontos|**Finalizada**|
|US15|Excluir Cadastro de Paciente|2 pontos|**Finalizada**|
|US25|Implementar machine learning (0 dias e 28 dias)|13 pontos|**Finalizada**|
|US32|Implementar Sidebar|8 pontos|Parcialmente entregue|
|TS09|Filtrar acesso as páginas pelo login|5 pontos|**Finalizada**|
|TS10|Configurar testes funcionais|5 pontos|Parcialmente entregue|

### 1.2. Burndown

![Burndown](images/sprint_3/burn3.png)

### 1.3. Velocity

![Velocity](images/sprint_3/velocity3.png)
![Legenda velocity](images/velocity_sub.png)

### 1.4. EVM

![EVM1](images/sprint_3/EVMs3a.png)

![EVM2](images/sprint_3/EVMs3b.png)

### 1.5. Métricas

#### 1.5.1. Cobertura de testes

![Coveralls](https://i.imgur.com/IIPShd4.png)


* <p align = "justify"> A cobertura de testes ao final da sprint ainda não está de acordo com o esperado que é de 90%, mas com a melhora do conhecimento de testes da equipe foi possível aumentar a cobertura mesmo com o aumento da quantidade de código no projeto.

#### 1.5.2. Duplicidade de Código

![Duplicidade](https://i.imgur.com/sBEjkRG.png)
![Duplicidade](https://i.imgur.com/CYRl4Ni.png)
![Duplicidade](https://i.imgur.com/5zC9HUd.png)
![Duplicidade](https://i.imgur.com/yT8gIvS.png)
![Duplicidade](https://i.imgur.com/XyinxfM.png)

* <p align = "justify"> A duplicidade de código está em um nível aceitável, mas a equipe irá refatorar o que for possível para diminuir a quantidade de código duplicado.

#### 1.5.3. Complexidade Ciclomátrica

#### 1.5.3.1. Model

![Complexidade model](https://i.imgur.com/h2QmJCA.png)

#### 1.5.3.2. View

![Complexidade view](https://i.imgur.com/F8K9H6N.png)

#### 1.5.3.3. Tests

![Complexidade test](https://i.imgur.com/2xMwEpN.png)

* <p align = "justify"> O único método com rank B ao final da última sprint passou a ter rank A ao final dessa sprint, com isso temos todos os métodos com rank A.

#### 1.5.4. Densidade de Comentários

#### 1.5.4.1. Model

![Complexidade model](https://i.imgur.com/Lwzx4kg.png)

#### 1.5.4.2. View

![Complexidade view](https://i.imgur.com/S4mAYf3.png)

#### 1.5.4.3. Tests

![Complexidade test](https://i.imgur.com/uGXvVy7.png)

* <p align = "justify"> A densidade de comentários está abaixo do esperado, a equipe trabalhará para que os indicadores atinjam bons níveis ao desenvolver do projeto.

#### 1.5.5. Violações à Folha de Estilo

* <p align = "justify"> Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.

## 2. Retrospectiva

### 2.1. Pontos Positivos

* Bastante tempo
* Maior produtividade
* Marcelo
* Comunicação com o cliente melhorou
* Equipe está mais madura
* Comunicação melhor
* Menos conflitos no código

### 2.2. Pontos Negativos

* Escopo da história mal definido
* Duas pessoas trabalhando na mesma coisa
* Histórias modificadas durante a Sprint

### 2.3. A melhorar

* Mais atenção aos critérios de aceitação
* Validar melhor as histórias
