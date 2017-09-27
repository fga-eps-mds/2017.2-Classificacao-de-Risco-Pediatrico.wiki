## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|31 de agosto de 2017| 0.1| Definição de Template| Thiago Lima|
|13 de setembro de 2017|1.0|Primeira versão do documento|Marco Kuroiva|
|26 de setembro de 2017|1.1| Correções nas Análises dos Riscos| Marco Kuroiva|


## 1 - Introdução

<p align="justify">Este documento visa estabelecer o processo do qual será utilizado para conduzir as atividades de gerenciamento de risco do projeto. Para isso, será definido um conjunto de técnicas e de identificação de risco, a forma com que os riscos serão categorizados e sub categorizados, as ferramentas utilizadas para realizar análises quantitativa e qualitativa de cada risco, como o planejamento de respostas será feito, entre outras atividades.</p>

## 2 - Gerenciamento dos Riscos do Projeto

<p align="justify">O Gerenciamento dos Riscos é parte fundamental de um projeto de Software. Nele, estão incluídas atividades como processos de planejamento, identificação, análise, planejamento de respostas e controle de riscos. para a definição e realização dessas atividades, será utilizado como guia o Project Management Body of Knowledge (PMBOK).</p>

### 2.1 - Metodologia

<p align="justify">Este projeto se baseia no guia PMBOK e abordará algumas de suas técnicas e práticas que serão aplicadas pelas equipes de Gestão de Portfólios e Projetos de Software (GPP) e Métodos de Desenvolvimento de Software (MDS).</p>

### 2.2 - Responsabilidades

<p align="justify">Como os riscos devem ser monitorados e controlados, para garantir que cada risco receba atenção adequada, devem ser definidos responsáveis para cada um.
Os responsáveis devem ser da equipe de gerenciamento (GPP) e seguir o plano de ação definido no Plano de Gerenciamento de Risco.</p>

## 3 - Identificação dos Riscos

<p align="justify">Na identificação de riscos, o PMBOK apresenta uma algumas técnicas para a coleta de informações, como Brainstorming, Técnica Delphi, SWOT, Entrevistas e Análise da causa principal. Destas, foram utilizadas:</p>

* **Brainstorming:** A ideia do brainstorming é de reunir a equipe do projeto em uma sessão e aproveitar os vários pontos de vista do projeto para se obter uma lista de riscos.
* **Análise da causa principal:** Ao realizar esta análise e identificar a causa principal de um risco, é possível identificar mais facilmente ações preventivas e de mitigação.
* **SWOT:** Trata-se de uma análise da organização e do seu contexto para a identificação de forças, fraquezas, oportunidades e ameaças.


### 3.1 - Estrutura Analítica dos Riscos

<p align="justify">Uma das ferramentas para agrupar as possíveis causas de riscos que o PMBOK recomenda é a Estrutura Analítica dos Riscos (EAR). Trata-se de uma árvore que possui uma hierarquia com categorias e subcategorias que ajuda a equipe a considerar a fonte do risco para poder tratá-lo adequadamente. Cada projeto pode ter a sua própria EAR, que considere as características específicas da organização.
Para o atual projeto, foi definida a seguinte EAR:</p>

![EAR](images/EAR.png)

#### 3.2 - Descrição da EAR

* Técnico

|Subcategoria|Descrição|
|:----------:|:-------:|
|Requisitos|Envolve os riscos que podem ser gerados em decorrência de erros na elicitação de requisitos|
|Tecnologia|São os riscos relacionados à tecnologia utilizada para o desenvolvimento, como ferramentas e ambiente|
|Interfaces|São os riscos gerados a partir da complexidade do desenvolvimento e à usabiliade do produto|
|Qualidade| Inclui os riscos relacionados às características e métricas do produto final|

* Externo

|Subcategoria|Descrição|
|:----------:|:-------:|
|Mercado|Envolve os riscos relacionados às variáveis de negócios, concorrância e mercado|
|Cliente|São os riscos que relacionados ao cliente e ao que ele pode fornecer à organização|

* Organizacional

|Subcategoria|Descrição|
|:----------:|:-------:|
|Dependências do Projeto|Envolve os riscos de fatores organizacionais que possam afetar as atividades da organização|
|Financiamento|São os riscos financeiros do pojeto|
|Priorização|Inclui os riscos de tomada de decisão das atividades|
|Recursos Humanos|São os riscos relacionados aos membros da organização|

* Gerenciamento de Projeto

|Subcategoria|Descrição|
|:----------:|:-------:|
|Planejamento|Sâo riscos gerados nas atividades de planejamento do projeto|
|Controle|Inclui os riscos de durante o monitoramento de atividades e controle das mesmas|
|Comunicação|São os riscos relacionados ao uso de ferramentas de comunicação e a forma com que a informação flui entre os membros da organização|

## 4 - Registro dos Riscos

<p align="justify">Os riscos são organizados em 2 grandes grupos: <b>positivos</b> e <b>negativos</b>, desta forma, a equipe se torna capaz de visualizar e se preparar tanto para as ameaças quanto para as oportunidades do projeto.</p>

### 4.1 - Documentação dos Riscos

A os riscos identificados devem ser organizados, no primeiro momento, em uma tabela com as colunas:

|Risco|Descrição|Impacto| Categoria do EAR | Subcategoria do EAR |
|:---:|:-------:|:-----:|:----------------:|:-------------------:|

<p align="justify">Na coluna “Riscos”, deve-se identificar o risco com o prefixo “RP”, para riscos positivos ou “RN” para riscos negativos, seguido do seu número; na coluna “Descrição”, uma breve explicação sobre o risco e em “Impacto”, identificar as consequências provocadas pela concretização deste risco.</p>

## 5 - Análise dos Riscos

<p align="justify">De acordo com o PMBOK, a análise qualitativa dos riscos é “o processo de priorização de riscos para análise ou ação adicional através da avaliação e combinação de sua probabilidade de ocorrência e impacto”.</p>

Para a realização desta análise, o PMBOK apresenta a matriz de probabilidade e impacto, que visa categorizar os riscos de acordo com a sua probabilidade e o seu impacto no projeto. Tendo em vista o resultado destes, é possível definir a matriz onde esses fatores, juntos, definem o nível de prioridade na qual o risco deve ser tratado. Observe como esses dados devem ser representados nos tópicos [5.1](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Riscos#51---probabilidade), [5.2](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Riscos#52---impacto) e [5.3](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Riscos#53---prioridade)

<p align="justify">Do ponto de vista quantitativo, a análise "é o processo de analisar numericamente o efeito dos riscos identificados nos objetivos gerais do projeto”. As informações quantitativas obtidas a partir dessa análise corroboram com a tomada de decisões e planos de ação de cada risco identificado.No atual projeto, a análise quantitativa apresentará como saídas a atualização da:</p>

* Análise probabilística do projeto: Algumas estimativas são feitas e os custos e cronograma passam por uma reavaliação, de modo que, uma reserva de contingência deve ser definida. Neste projeto, a reserva de custo representará 15% do orçamento.
* Lista priorizada de riscos quantificados: Esta lista inclui os riscos que apresentam maior ameaça ou maior oportunidade para o projeto.

### 5.1 - Probabilidade

|Classificação da probabilidade|Intervalo|Representação na matriz|
|:---:|:---:|:---:|
|Muito baixa|Menor que 20%|1|
|Baixa|Entre 21% e 40%|2|
|Média|Entre 41% a 60%|3|
|Alta|Entre 61% e 80%|4|
|Muito Alta|Acima de 80%|5|

### 5.2 - Impacto

|Classificação do Impacto|Representação na matriz|
|:---:|:---:|
|Muito baixa|1|
|Baixa|2|
|Média|3|
|Alta|4|
|Muito Alta|5|

### 5.3 - Prioridade

A tabela abaixo, é uma matriz que define a prioridade de um determinado risco, baseando-se no cálculo de Probabilidade x Impacto.

![Tabela prob x impact](images/tabela_prob_impact.png)

A partir dos índices de Prioridade definidos acima, classificamos da seguinte forma:

![Tabela de prioridade](images/tabela_prioridade.png)


## 6 - Planejamento de Respostas aos Riscos

<p align="justify">Com a identificação dos riscos é realizado o planejamento das respostas aos riscos, com a finalidade de desenvolver opções e ações para aumentar assim as oportunidades e reduzir as ameaças aos objetivos do projeto. Será utilizado as ferramentas de estratégias para riscos negativos ou ameaças e para riscos positivos ou oportunidades e suas respectivas ações.</p>
O PMBOK apresenta quatro estratégias para os riscos negativos:

**Prevenir:** A prevenção de riscos é uma estratégia de resposta ao risco em que a equipe do projeto age para eliminar a ameaça ou proteger o projeto contra o seu impacto. Ela envolve a alteração do plano de gerenciamento do projeto para eliminar totalmente a ameaça.

**Transferir:** Transferir o risco simplesmente passa a responsabilidade de gerenciamento para outra parte, mas não o elimina.

**Mitigar:** Mitigação de riscos é uma estratégia de resposta ao risco em que a equipe do projeto age para reduzir a probabilidade de ocorrência, ou impacto do risco.</p>

**Aceitar:** A aceitação de risco é uma estratégia de resposta pela qual a equipe do projeto decide reconhecer a existência do risco e não agir.Essa estratégia indica que a equipe do projeto decidiu não alterar o plano de gerenciamento do projeto para lidar com um risco, ou não conseguiu identificar outra estratégia de resposta adequada.

Existem também quatro outras estratégias para os riscos positivos:

**Explorar:** A estratégia explorar pode ser selecionada para riscos com impactos positivos quando a organização deseja garantir que a oportunidade seja concretizada.

**Melhorar:** A estratégia melhorar é usada para aumentar a probabilidade e/ou os impactos positivos de uma oportunidade.

**Compartilhar:** Compartilhar um risco positivo envolve a alocação integral ou parcial da responsabilidade da oportunidade a um terceiro que tenha mais capacidade de explorar a oportunidade para benefício do projeto.

**Aceitar:** Aceitar uma oportunidade é estar disposto a aproveitá-la caso ela ocorra, mas não persegui-la ativamente


## 7 - Controle dos Riscos

<p align="justify">Segundo o PMBOK, controlar os riscos é o processo de implementação de planos de respostas aos riscos, acompanhamento dos riscos identificados, monitoramento dos riscos residuais, identificação de novos riscos e avaliação da eficácia do processo de riscos durante todo o projeto.
Durante o projeto, o riscos se encontrarão sob constante reavaliação e para a realização de um controle efetivo, a equipe estará sujeita a reuniões periódicas, execução do plano de comunicação, do plano de qualidade, monitoramento do EVM, entre outros. Desta forma, a equipe de Gerência estará sempre ciente dos custos, do andamento do projeto e da qualidade do produto, para que, caso haja necessidade, um plano de ação possa ser tomado em relação à algum risco.</p>

## 8 - Referências

* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.
