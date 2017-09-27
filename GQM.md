## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|17 de setembro de 2017|1.0|Abertura do documento e primeira versão.|Marco Kuroiva|
|22 de setembro de 2017|1.1| Redefinição das métricas |Marco Kuroiva|
|23 de setembro de 2017|1.2| Detalhamento das métricas|Marco Kuroiva|
|25 de setembro de 2017|1.3| Atualização das métricas|Marco Kuroiva|
|26 de setembro de 2017|1.3.1| Atualização Sumário|Jhonatan Alves|

# Sumário

[1 - Introdução](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/GQM#1---introdu%C3%A7%C3%A3o)

[2 - Definição do GQM](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/GQM#2---defini%C3%A7%C3%A3o-do-gqm)

>[2.1 - Objetivos](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/GQM#21---objetivos)

>[2.2 - Questões](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/GQM#22---quest%C3%B5es)

>[2.3 - Métricas](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/GQM#23---m%C3%A9tricas)

>[2.4 - Rastreabilidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/GQM#24---rastreabilidade)

[3 - Referências Bibliográficas](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/GQM#3---refer%C3%AAncias-bibliogr%C3%A1ficas)

## 1 - Introdução

<p align="justify">Este documento visa apresentar como cada métrica foi selecionada por meio da abordagem Goal-Question-Metric (GQM) e seguindo o Plano de Gerenciamento de Qualidade, além de detalhar a sua forma de coleta.</p>

## 2 - Definição do GQM

<p align="justify">De acordo com Basili (1994), para que uma medição seja efetiva, ela deve:</þ>

* Ser orientada por objetivos específicos
* Ser aplicada em todo o ciclo de vida do produto
* Ser interpretada baseada no contexto da organização.

<p align="justify">Baseando-se nessa hipótese, o GQM, apresenta um modelo com três camadas (ou níveis), que parte de um ponto mais abstrato que é o objetivo da organização ou equipe até o menos abstrato, as métricas. No atual contexto, aplicamos esta abordagem como uma forma de garantir que as métricas agreguem valor ao projeto.</p>


### 2.1 - Objetivos

**O1 - Garantir a qualidade do software**

<p align="justify"> Garantir a qualidade do software representa uma série de vantagens no contexto organizacional. Além de assegurar que o software funcione corretamente, um software de qualidade reduz substancialmente o custo com manutenção e apresenta boas práticas da programação, respeitando a folha de estilo e o seu paradigma (orientado a objetos).</p>

|Objetivo|O1 - Garantir qualidade do software|
|:--:|:--:|
|Analisar|O código|
|Com o propósito de| Avaliar e garantir|
|Com respeito a|Qualidade do software|
|Sob o ponto de vista dos|Desenvolvedores|
|No contexto do|Projeto CRP|

### 2.2 - Questões

**Q1 - Quão manutenível está o código?**

<p align="justify">Tornar o código manutenível é de grande importância para qualquer organização. No futuro, isso pode significar a diferença entre evoluir o produto ou ter que refazê-lo. No geral, começar um projeto do zero é muito mais caro, portanto é importante prezar pela manutenibilidade do mesmo.</p>

**Q2 - O código foi testado?**

<p align="justify">Testar o código estabelece a confiança de que o sistema realiza aquilo que deveria realizar e que não realiza aquilo que não deveria. Trata-se de uma das formas mais diretas de se medir qualidade de um software e o seu principal objetivo é encontrar defeitos.</p>

**Q3 - O código está inteligível?**

<p align="justify">Existem vários fatores que podem interferir na dificuldade de se entender um código, seguir uma folha de estilo, e documentar a nível de código são práticas que podem deixá-lo muito mais claro.</p>

### 2.3 - Métricas

|Métrica|M1 - Número de linhas por método |
|:--:|:--:|
|Objetivo da Medição|Avaliar a distribuição do código entre os métodos|
|Descrição|Trata-se de uma contagem de (LOC) linhas de código e do número total de métodos e a razão entre eles. Esta métrica ajuda a avaliar a atomicidade dos métodos.|
|Fórmula|Número de linhas/número de métodos|
|Escala|Racional|
|Coleta|Responsáveis: Equipe de GPP<br/> Periodicidade: Ao fim de cada iteração ou sprint|
|Procedimentos|Executar o Radon a partir do comando “radon raw <diretório>”|
|Análise|AMLOC <= 10 - Bom (Esperado)</br>10 > AMLOC <= 13 Regular</br>AMLOC >13 Ruim |
|Providênicias|Identificar métodos com um número elevado de linhas e considerar a sua refatoração.|


|Métrica|M1 - Complexidade Ciclomática|
|:--:|:--:|
|Objetivo da Medição|Encontrar código altamente complexo e avaliar se ele precisa ser refatorado|
|Descrição|A complexidade ciclomática traduz o número de “caminhos” que o algoritmo pode seguir em um determinado bloco de código. É considerado um sinal de instabilidade quando um bloco possui uma complexidade exagerada.|
|Fórmula|Se o bloco de código for representado em um grafo direcionado:<br/>E-N+2xP<br/>Onde:<br/>E = Quantidade de setas<br/>N = Quantidade de nós<br/>P = Quantidade de componentes conectados|
|Escala|Intervalar|
|Coleta|Responsáveis: Equipe de GPP<br/>Periodicidade: Ao fim de cada iteração ou sprint |
|Procedimentos|Executar o Radon a partir do comando “radon cc <diretório>”|
|Análise|De acordo com a documentação da ferramenta Radon:<br/> 1-5 : A : baixo risco, bloco simples<br/>6-10 : B : baixo risco, bloco bem estruturado<br/>11-20: C: risco moderado, um pouco complexo<br/>21-30: D: risco acima do moderado, bloco complexo<br/>31-40: E: alto risco, complexidade alarmante<br/>41+: F: altíssimo risco, bloco instável|
|Providênicias|Caso de um indicador com o ranking abaixo de ‘C’, considerar a refatoração do método|

|Métrica|M2 - Duplicidade de Código|
|:--:|:--:|
|Objetivo da Medição|Identificar códigos parecidos ou idênticos.|
|Descrição|Existe um princípio na programação chamado DRY (Don’t Repeat Yourself), ele se baseia na ideia de que o código deve ser singular, evitando redundâncias e futuras contradições no código que poderiam gerar bugs|
|Fórmula|-|
|Escala|Nominal (Mass)|
|Coleta|Responsáveis: Equipe de GPP<br/>Periodicidade: Ao fim de cada iteração ou sprint|
|Procedimentos|Verificar as issues de duplicação no codeclimate|
|Análise|Se: <br/>Mass < 100 - ok <br/> 100 > Mass < 300 - avaliar  <br/>Mass > 300 - refatorar|
|Providênicias|Considerar criar uma história técnica para a refatoração do código|

|Métrica|M3 - Cobertura de Testes|
|:--:|:--:|
|Objetivo da Medição|Avaliar o percentual do código que passou por procedimentos de testes unitários.|
|Descrição|Trata-se da razão entre o número total de linhas de código e o número de linhas testadas.|
|Fórmula|linhas testadas/LOC*100 %|
|Escala|Racional|
|Coleta|Responsáveis: Equipe de GPP<br/>Periodicidade: Ao fim de cada iteração ou sprint|
|Procedimentos|Executar  comando “py.test --cov=<diretório>”, para um relatório na web, execute ‘coverage html”|
|Análise|Para a primeira release: Esperado >= 30%<br/> Para a segunda release: Esperado >= 90%|
|Providênicias|Alocar mais membros para a realização de testes<br/>Gerar mais histórias técnicas focadas em testes<br/>Aplicar a política de sempre testar assim que implementar|

|Métrica|M4 - Violações à Folha de Estilo|
|:--:|:--:|
|Objetivo da Medição|Certificar de que a folha de estilo está sendo rigorosamente obedecida|
|Descrição|Contagem do número de vezes que alguma regra da folha de estilo foi violada|
|Fórmula|-|
|Escala|Nominal|
|Coleta|Responsáveis: Equipe de GPP</br>Periodicidade: Ao fim de cada iteração ou sprint|
|Procedimentos|Executar o comando “flake8 --count .”|
|Análise|Não será aceita nenhuma violação à folha de estilo|
|Providênicias|O código deve passar pela análise do flake8 antes de ser commitado|

|Métrica|M5 - Comentários por liha de código|
|:--:|:--:|
|Objetivo da Medição|Garantir que o código esteja bem documentado a nível de código.|
|Descrição|Os comentários são a documentação a nível de código, e se bem aplicados, tornam o código mais fácil de ser compreendido.|
|Fórmula|Linhas de Comentários/Linhas de Código|
|Escala|Racional|
|Coleta|Responsáveis: Equipe de GPP</br>Periodicidade: Ao fim de cada iteração ou sprint|
|Procedimentos|Executar o comando “radon raw <diretório>”|
|Análise|Estudos realizados por Capers Jones na IBM indicaram que a densidade de um comentário a cada 10 sentenças parecia ser o número ótimo para clareza do código|
|Providênicias|Caso o número esteja abaixo de 0.1 em algum bloco de código, incentivar o uso de comentários nos códigos como uma forma de documentação.|


### 2.4 - Rastreabilidade

![Rastreabilidade](images/rastreabilidade.png)

## 3 - Referências Bibliográficas

* BASILI, Victor R (1992). Software modeling and measurement: the Goal/Question/Metric paradigm.
* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.
