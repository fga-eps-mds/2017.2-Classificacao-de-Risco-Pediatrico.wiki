## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|17 de setembro de 2017|0.1| Abertutra do documento e definição de Template|Marco Kuroiva|
|17 de setembro de 2017|0.2| Definição do GQM|Marco Kuroiva|
|20 de setembro de 2017|1.0| Redefinição do template e primeira versão completa|Marco Kuroiva|
|26 de setembro de 2017|1.1| Atualização das Ferramentas|Marco Kuroiva|
|26 de setembro de 2017|1.1.1| Atualização Sumário|Jhonatan Alves|


# Sumário
[1- Introdução](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#1---introdu%C3%A7%C3%A3o)

[2- Planejamento](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#2---planejamento)

>[2.1 - Ferramentas e Técnicas do Plano](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#21---ferramentas-e-t%C3%A9cnicas-do-plano)

>>[2.1.1 - Custo de Qualidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#211---custo-de-qualidade)

>>[2.1.2 - Métricas de Qualidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#212---m%C3%A9tricas-de-qualidade)

>>[2.1.3 - Auditorias de Qualidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#213---auditorias-de-qualidade)

>>[2.1.4 - Inspeção](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#214---inspe%C3%A7%C3%A3o)

>>[2.1.5 - GQM](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#215---gqm)

[3- Garantia de Qualidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#3---garantia-de-qualidade)

[4- Monitoramento e Controle](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#4---monitoramento-e-controle)

>[4.1 - Ferramentas para a coleta das métricas](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#41---ferramentas-para-a-coleta-das-m%C3%A9tricas)

[5- Referências](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade#5---refer%C3%AAncias)

## 1 - Introdução

<p align="justify">De acordo com o PMBOK, o gerenciamento da qualidade do projeto trabalha para garantir que os requisitos do projeto, incluindo os requisitos do produto, sejam cumpridos e validados. Este documento visa o planejamento da aplicação de técnicas de medição para a garantia da qualidade do produto final. O processo de gerenciamento da qualidade do projeto inclui as atividades de: Planejar o Gerenciamento de Qualidade, Realizar Garantia da Qualidade e Realizar o Controle da Qualidade.</p>

## 2 - Planejamento

<p align="justify">Para realização de medições efetivas dentro do contexto de software, a seleção das métricas, a forma de coleta e as ferramentas são parte fundamental, o que pode ser definido durante a etapa de planejamento.</p>

### 2.1 - Ferramentas e Técnicas do Plano

#### 2.1.1 - Custo de Qualidade

<p align="justify">O Custo de Qualidade reflete em todas as atividades do projeto que surgiram a partir de investimentos na prevenção do não-cumprimento dos requisitos, na avaliação do produto ou serviço quanto ao cumprimento dos requisitos, e ao não-cumprimento dos requisitos (retrabalho). Estes custos podem ser separados em 2 categorias:</p>

* Custo de Conformidade: Descrevem a Prevenção dos custos, ou seja, treinamentos, documentação de processos, equipamentos; e custos de avaliação, como testes, inspeções, entre outros.
* Custo da Falta de conformidade: Descrevem os custos provocado pelo retrabalho, descarte de artefatos por falhas, trabalhos de garantias, etc.

#### 2.1.2 - Métricas de Qualidade

<p align="justify">Uma métrica da qualidade especificamente descreve um atributo de projeto ou produto e como o processo de controle da qualidade o medirá. A medição é um valor real. A tolerância define as variações aceitáveis na métrica.(PMBOK, pág 242)</p>

Neste projeto, as métricas serão definidas de acordo com a aplicação da abordagem do GQM, que será explicitado adiante e detalhado no documento [GQM](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/GQM).

#### 2.1.3 - Auditorias de Qualidade

<p align="justify">Uma auditoria da qualidade é uma revisão estruturada e independente para determinar se as atividades do projeto estão cumprindo as políticas, os processos e os procedimentos da organização e do projeto. Os objetivos de uma auditoria da qualidade podem incluir:</p>

* Identificar todas as boas e melhores práticas sendo implementadas;
* Identificar todas as não conformidades, lacunas e deficiências;
* Compartilhar as boas práticas introduzidas ou implementadas em projetos similares na organização e/ou no setor;
* Oferecer apoio proativo de forma positiva para melhorar a implementação de processos, a fim de ajudar a equipe a aumentar a produtividade; e
* Destacar as contribuições de cada auditoria no repositório de lições aprendidas da organização.

(PMBOK, pág 252)

#### 2.1.4 - Inspeção

<p align="justify">Uma inspeção é o exame de um produto de trabalho para determinar se o mesmo está em conformidade com os padrões documentados. Os resultados de uma inspeção geralmente incluem medições e podem ser conduzidos em qualquer nível. Por exemplo, é possível inspecionar os resultados de uma única atividade ou o produto final de um projeto. As inspeções podem ser chamadas de revisões, revisões por pares, auditorias ou homologações (em inglês, walkthroughs). Em algumas áreas de aplicação, esses termos têm significados mais restritos e específicos. As inspeções também são usadas para validar os reparos dos defeitos. (PMBOK, pág 252) </p>

#### 2.1.5 - GQM

<p align="justify">Para a definição e seleção das métricas, será utilizada a abordagem GQM (Goal-Question-Metric), que propõe um modelo de medição com três níveis:</p>

* Nível Conceitual (Goal - Objetivo): Define-se um objetivo à um objeto, que pode ser um produto, processo ou recurso.
* Nível Operacional (Question - Pergunta): De cada objetivo, derivam-se questões, que tentam caracterizar o objetivo a partir de determinado ponto de vista.
* Nível Quantitativo (Metric - Métrica): As métricas são definidas com o objetivo de responder às perguntas.

Todo o GQM se encontra no seguinte documento: [GQM](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/GQM)

## 3 - Garantia de Qualidade

<p align="justify">Realizar a garantia da qualidade é o processo de auditoria dos requisitos de qualidade e dos resultados das medições de controle de qualidade para garantir o uso dos padrões de qualidade e definições operacionais apropriados. O principal benefício deste processo é a facilitação do aprimoramento dos processos de qualidade. </p>

## 4 - Monitoramento e Controle
<p align="justify">Controlar a qualidade é o processo de monitoramento e registro dos resultados da execução das atividades de qualidade para avaliar o desempenho e recomendar as mudanças necessárias. Os principais benefícios deste processo incluem: (1) identificar as causas da baixa qualidade do processo ou do produto e recomendar e/ou tomar medidas para eliminá-las; e (2) validar a conformidade das entregas e do trabalho do projeto com os requisitos necessários à aceitação final especificados pelas principais partes interessadas. (PMBOK, pág 248)</p>

<p align="justify">No contexto do atual projeto, serão utilizadas ferramentas para coleta das métricas que apontarão as causas da baixa qualidade do software. Já validação será feita com a aplicação de uma técnica de revisão (Walkthrough), que serve para confirmar que os requisitos estão sendo atendidos.</p>

### 4.1 - Ferramentas para a coleta das métricas
As principais ferramentas para a realização da coleta das métricas são:
* **Flake8**: Monitora se a folha de estilo está sendo seguida
* **Pytest-cov**: Analisa a cobertura dos testes
* **Radon**: Analisa métricas simples como quantidade de linhas e quantidade comentários, e complexidade ciclomática
* **Codeclimate** : Ajuda a identificar Duplicação de Código.

## 5 - Referências

* BASILI, Victor R (1992). Software modeling and measurement: the Goal/Question/Metric paradigm.
* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.
