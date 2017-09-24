## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|17 de setembro de 2017|1.0|Abertura do documento e primeira versão.|Marco Kuroiva|
|22 de setembro de 2017|1.1| Redefinição das métricas |Marco Kuroiva|
|23 de setembro de 2017|1.2| Detalhamento das métricas|Marco Kuroiva|

# Sumário

## 1 - Introdução

Este documento visa apresentar como cada métrica foi selecionada por meio da abordagem Goal-Question-Metric (GQM) e seguindo o Plano de Gerenciamento de Qualidade, além de detalhar a sua forma de coleta.

## 2 - Definição do GQM

De acordo com Basili (1994), para que uma medição seja efetiva, ela deve:

* Ser orientada por objetivos específicos
* Ser aplicada em todo o ciclo de vida do produto
* Ser interpretada baseada no contexto da organização.

Baseando-se nessa hipótese, o GQM, apresenta um modelo com três camadas (ou níveis), que parte de um ponto mais abstrato que é o objetivo da organização ou equipe até o menos abstrato, as métricas. No atual contexto, aplicamos esta abordagem como uma forma de garantir que as métricas agreguem valor ao projeto.


### 2.1 - Objetivos

**O1 - Garantir a qualidade do software**

Garantir a qualidade do software representa uma série de vantagens no contexto organizacional. Além de assegurar que o software funcione corretamente, um software de qualidade reduz substancialmente o custo com manutenção e apresenta boas práticas da programação, respeitando a folha de estilo e o seu paradigma (orientado a objetos).

|Objetivo|O1 - Garantir qualidade do software|
|:--:|:--:|
|Analisar|O código|
|Com o propósito de| Avaliar e garantir|
|Com respeito a|Qualidade do software|
|Sob o ponto de vista dos|Desenvolvedores|
|No contexto do|Projeto CRP|

### 2.2 - Questões

**Q1 - O código está bem modularizado?**

Diz respeito à uma boa prática da programação, que reflete na atomicidade dos métodos. Um código bem modularizado é mais fácil de se entender, manter e testar, além de obedecer o paradigma orientado a objetos.

**Q2 - O código foi testado?**

Testar o código estabelece a confiança de que o sistema realiza aquilo que deveria realizar e que não realiza aquilo que não deveria. Trata-se de uma das formas mais diretas de se medir qualidade de um software e o seu principal objetivo é encontrar defeitos.

**Q3 - O código segue uma folha de estilo?**

Seguir uma folha de estilo significa estabelecer um padrão estético para o código, tornando-o mais impessoal e evitando más práticas que possam ameaçar a sua legibilidade.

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

|Métrica|M2 - Cobertura de Testes|
|:--:|:--:|
|Objetivo da Medição|Avaliar o percentual do código que passou por procedimentos de testes unitários.|
|Descrição|Trata-se da razão entre o número total de linhas de código e o número de linhas testadas.|
|Fórmula|LOC/linhas testadas|
|Escala|Racional|
|Coleta|Responsáveis: Equipe de GPP<br/>Periodicidade: Ao fim de cada iteração ou sprint|
|Procedimentos|Executar  comando “py.test --cov=<diretório>”, para um relatório na web, execute ‘coverage html”|
|Análise|Para a primeira release: Esperado >= 30%<br/> Para a segunda release: Esperado >= 90%|
|Providênicias|Alocar mais membros para a realização de testes<br/>Gerar mais histórias técnicas focadas em testes<br/>Aplicar a política de sempre testar assim que implementar|


|Métrica|M3 - Complexidade Ciclomática|
|:--:|:--:|
|Objetivo da Medição||
|Descrição||
|Fórmula||
|Escala||
|Coleta|Responsáveis: Equipe de GPP<br/>Periodicidade: Ao fim de cada iteração ou sprint |
|Procedimentos|Executar o Radon a partir do comando “radon cc <diretório>”|
|Análise|De acordo com a documentação da ferramenta Radon:<br/> 1-5 : A : baixo risco, bloco simples<br/>6-10 : B : baixo risco, bloco bem estruturado<br/>11-20: C: risco moderado, um pouco complexo<br/>21-30: D: risco acima do moderado, bloco complexo<br/>31-40: E: alto risco, complexidade alarmante<br/>41+: F: altíssimo risco, bloco instável|
|Providênicias|Caso de um indicador com o ranking abaixo de ‘C’, considerar a refatoração do método|

|Métrica|M4 - Duplicidade de Código|
|:--:|:--:|
|Objetivo da Medição|Identificar códigos parecidos ou idênticos.|
|Descrição|Código duplicado é um indicador de que um bloco de código poderia ser separado em um método e para ser utilizado mais uma vez, ao invés de repeti-lo.|
|Fórmula|-|
|Escala||
|Coleta|Responsáveis: Equipe de GPP<br/>Periodicidade: Ao fim de cada iteração ou sprint|
|Procedimentos||
|Análise||
|Providênicias|Considerar criar uma história técnica para a refatoração do código|


|Métrica|M5 - Violações à Folha de Estilo|
|:--:|:--:|
|Objetivo da Medição|Certificar de que a folha de estilo está sendo rigorosamente obedecida|
|Descrição|Contagem do número de vezes que alguma regra da folha de estilo foi violada|
|Fórmula|-|
|Escala|Nominal|
|Coleta|Responsáveis: Equipe de GPP</br>Periodicidade: Ao fim de cada iteração ou sprint|
|Procedimentos|Executar o comando “flake8 --count .”|
|Análise|Não será aceita nenhuma violação à folha de estilo|
|Providênicias|O código deve passar pela análise do flake8 antes de ser commitado|


### 2.4 - Rastreabilidade

![Rastreabilidade](images/rastreabilidade.png)

## 3 - Referências Bibliográficas

* BASILI, Victor R (1992). Software modeling and measurement: the Goal/Question/Metric paradigm.
*  PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.
