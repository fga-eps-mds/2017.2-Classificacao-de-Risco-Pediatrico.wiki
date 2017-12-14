## Período

**Data de Início**: 15 de Outubro de 2017

**Data de Término**: 21 de Outubro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 45 pontos de história

**Pontos Entregues**: 34 pontos

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|TS07|Refatorar navegação entre páginas	|8 pontos|**Finalizada**|
|TS08|Refatorar front end|13 pontos|**Finalizada**|
|TS09|Filtrar acesso as páginas pelo login|5 pontos|Não entregue|
|US02|Excluir Usuário|8 ponto|**Finalizada**|
|US04|Editar Cadastro de Paciente|2 pontos|**Finalizada**|
|US05|Adicionar Fila|3 pontos|Parcialmente entregue|
|US06|Selecionar o paciente a ser classificado|3 pontos|Parcialmente entregue|
|US07|Visualizar Cadastro de Paciente|3 pontos|**Finalizada**|

### 1.2. Burndown

![Burndown](images/sprint_2/burn2.png)

### 1.3. Velocity

![Velocity](images/sprint_2/velocity2.png)
![Legenda velocity](images/velocity_sub.png)

### 1.4. EVM

![EVM1](images/sprint_2/EVMs2a.png)

![EVM2](images/sprint_2/EVMs2b.png)

### 1.5. Quadros

#### 1.5.1. Conhecimento

![Conhecimento0](https://i.imgur.com/v5BU372.png)

#### 1.5.2. Pareamento

![Pareamento0](https://camo.githubusercontent.com/3ca1eb64170f108a328440548dd73b4fc88065c7/68747470733a2f2f692e696d6775722e636f6d2f76576456424b532e706e67)

### 1.6. Métricas

#### 1.6.1. Cobertura de testes

![Coveralls0](https://i.imgur.com/Fquqone.png)


* <p align = "justify"> A cobertura de testes ainda não se encontra em um valor aceitável para a segunda release, que é de pelo menos 90%. Mas foi notável a melhora de conhecimento sobre testes dentro do time, e como esse conhecimento está começando a se espalhar pela equipe.

#### 1.6.2. Duplicidade de Código

[Relatório de duplicidade](https://i.imgur.com/1hILUxt.jpg)

* <p align = "justify"> O duplicidade de código aumentou diante a observada na última sprint. Ainda não é preocupante, mas vai demandar uma sprint de refatoração em breve.

#### 1.6.3. Complexidade Ciclomátrica

![Complexidade](https://i.imgur.com/LdOjmrc.png)
![Complexidade](https://i.imgur.com/NwNvkco.png)

* <p align = "justify"> Os indicadores de Complexidade continuam satisfatórios. Só existe um método com uma complexidade fora do rank A, e nos só consideramos preocupante a partir do rank C.

#### 1.6.4. Densidade de Comentários

![Radon-Raw0_1](https://i.imgur.com/DglNtzs.png)
![Radon-Raw0](https://i.imgur.com/hY2mDAx.png)

* <p align = "justify"> A densidade de comentários diminuiu tanto nas views quanto nas models. Tentaremos adotar medidas para melhorar e volta-las para valores aceitáveis.


#### 1.6.5. Violações à Folha de Estilo

* <p align = "justify"> Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.

## 2. Retrospectiva

### 2.1. Pontos Positivos

* Pull Requests começaram mais cedo
* Proatividade
* Bom compartilhamento do conhecimento sobre testes
* Melhora de conhecimento em django
* Estamos conseguindo entregar mais e melhor

### 2.2. Pontos Negativos

* Conhecimento em testes ainda não ta ideal
* Horarios de pareamento difíceis
* Falta de tempo para parear
* Estórias muito dependentes na mesma sprint
* Demorando para validar com o médico
* Ainda existe dificuldades em django

### 2.3. A melhorar
* Melhorar pareamento e melhorar distribuição de estórias
* Tentar colocar estórias menos dependentes
* Toda semana tem que ter validações com o cliente
* Trocar ferramenta de comunicação
