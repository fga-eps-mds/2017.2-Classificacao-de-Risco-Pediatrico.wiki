## Histórico de Versões

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|31 de agosto de 2017| 0.1| Criação do Template inicial| Thiago Lima|
|5 de setembro de 2017| 0.2 | Criando itens 1, 2, 3 e 4 | Anderson Silva|
|14 de setembro de 2017| 0.3 | Criando itens 5 e 6 | Anderson Silva|
## Sumário

## 1- Objetivo

<p align="justify">O gerenciamento dos custos do projeto inclui os processos envolvidos em planejamento, estimativas, orçamentos, financiamentos, gerenciamento e controle dos custos, de modo que o projeto possa ser terminado dentro do orçamento aprovado.(PMBOK)</p>
O objetivo do documento é especificar como essas atividades foram realizadas pelo Análise de Risco.

## 2- Planejar o Gerenciamento de Custos

<p align="justify">O gerenciamento dos custos do projeto deve considerar os requisitos das partes interessadas para gerenciamento de custos. As diferentes partes interessadas medirão os custos do projeto de maneiras diferentes em tempos diferentes.(PMBOK)</p>

![](images/custosDependencias.png)


<p align="justify">Como pode ser observado pela imagem acima Planejar o Gerenciamento dos Custos é uma atividade que está agregada a diversas outras atividades, principalmente podemos citar a EAP, que é essencial para entendimento do projeto e seus entregáveis e também o cronograma que especifica a melhor os pacotes de entregáveis.</p>   

## 3- Estimar Custos

<p align="justify">A estimativa de custos é um processo que age com base nos entregáveis do projeto, com base nesses entregáveis é estimado o investimento monetário necessário para realizar a atividade/processo que consiste o projeto  Classificação de Risco Pediátrico.</p> 
<p align="justify">O PMBOK referência várias técnicas para estimar custos, foi definido que usaremos o modelo Estimativa de 3 pontos.</p> 
<p align="justify">O modelo Estimativa de 3 pontos foi escolhido entre outros fatores por oferece uma boa estimativa e não ser tão dependente de conhecimento prévio, diferindo de outras técnicas que o PMBOK sugere, que tem grande dependência, o papel do especialista pôde ser mais flexível, pois não usa apenas uma estimativa, aproximando valores com base em 3 estimativas temos um resultado mais realista, que conta com vários cenários de incertezas, essas variáveis levam em consideração diversos fatores, consequentemente aumentando a precisão da estimativa.</p>

<p align="justify">São usadas três estimativas para definir uma faixa aproximada do custo da atividade:</p>

* Mais provável (cM ). O custo da atividade, baseado num esforço de avaliação realista para o trabalho necessário e quaisquer outros gastos previstos.
* Otimista (cO ). Os custos da atividade são baseados na análise do melhor cenário para a atividade.
* Pessimista (cP). Os custos da atividade são baseados na análise do pior cenário para a atividade.

<p align="justify">Dependendo dos valores de distribuição assumidos na faixa das três estimativas, o custo esperado cE pode ser calculado usando uma fórmula. Duas fórmulas comumente usadas são as distribuições beta e triangular.</p>

As fórmulas são:

* Distribuição triangular. cE = (cO + cM + cP) / 3
* Distribuição Beta (da análise PERT tradicional). cE = (cO + 4cM + cP) / 6

<p align="justify">As estimativas de custos baseadas em três pontos com uma distribuição assumida fornecem uma duração esperada e esclarecem a faixa de incerteza sobre o custos esperados.</p>

## 4- Controlar Custos

<p align="justify">Controlar os custos é o processo de monitoramento do andamento do projeto para atualização no seu orçamento e gerenciamento das mudanças feitas na linha de base de custos. O principal benefício deste processo é fornecer os meios de se reconhecer a variação do planejado a fim de tomar medidas corretivas e preventivas, minimizando assim o risco (PMBOK).</p>

### 4.1- Gerenciamento do Valor Agregado 

<p align="justify">Gerenciamento do valor agregado (GVA) é uma metodologia que combina escopo, cronograma, e medições de recursos para avaliar o desempenho e progresso do projeto. É um método comumente usado para medição do desempenho dos projetos Ele integra a linha de base do escopo à linha de base dos custos e à linha de base do cronograma para formar a linha de base de medição do desempenho, que ajuda a equipe de gerenciamento do projeto a avaliar e medir o desempenho e progresso do projeto. É uma técnica de gerenciamento de projeto que requer a formação de uma linha de base integrada em relação à qual o desempenho pode ser medido na duração do projeto. Os princípios do GVA podem ser aplicados a todos os projetos de qualquer setor. O GVA desenvolve e monitora três dimensões chave para cada pacote de trabalho e conta de controle:
(PMBOK).</p>

### 4.2- Variação dos Custos

<p align="justify">Controlar os custos é o processo de monitoramento do andamento do projeto para atualização no seu orçamento e gerenciamento das mudanças feitas na linha de base de custos. O principal benefício deste processo é fornecer os meios de se reconhecer a variação do planejado a fim de tomar medidas corretivas e preventivas, minimizando assim o risco.</p>

|    Indicador    |  Descrição |        
|:----------:|:-------:|
| Valor planejado | Valor planejado (**VP**) é o orçamento autorizado designado ao trabalho agendado. | 
| Valor agregado | Valor agregado (**VA**) é a medida do trabalho executado expressa em termos do orçamento autorizado para tal trabalho. É o orçamento associado ao trabalho autorizado que foi concluído. |
| Custo real | Custo real (**CR**) é o custo realizado incorrido no trabalho executado de uma atividade, durante um período específico. É o custo total incorrido na execução do trabalho que o VA mediu. |

![](images/valorAgregadoExemplo.png)

[Clique aqui para ampliar](images/valorAgregadoExemplo.png)

<p align="justify">Ainda é necessário discorrer sobre indicadores que possam nos ajudar a entender a atual situação do projeto. Os indicadores são:</p>


|    Indicador    |  Significado | Formula         
|:----------:|:-------:|:-------:|
|Variação de Custos - VC|A quantidade de déficit ou excedente orçamentário em um determinado momento, expressa como a diferença entre o valor agregado e o custo real|**VC = VA – CR**. VC > 0 Custo mais baixo que o planejado. VC < 0 Custo mais alto que o planejado. VC = 0 Custo conforme planejado|
|Variação de Prazos - VP| A quantidade de tempo em que o projeto está adiantado ou atrasado em relação à data de entrega planejada, em um determinado momento, expressa como a diferença entre o valor agregado e o valor planejado|**VP = VA – VP**. VP > 0 Adiantado. VP < 0 Atrasado. VP = 0 No prazo|
|Índice de Desempenho de Custos|Uma medida da eficiência de custos dos recursos orçados expressa como a relação valor agregado/custo real| **DC = VA/CR**. IDC > 1 Custo mais baixo que o planejado. IDC < 1 Custo mais alto que o planejado . IDC = 1 Custo conforme planejado|
|Índice de Desempenho dos Prazos| Uma medida de eficiência do cronograma expressa como a relação do valor agregado/valor planejado| **IDP= VA/VP**. IDP > 1 Adiantado. IDP < 1 Atrasado. IDP = 1 No prazo|

## 5- Análise Tempo x Orçamento

<p align="justify">Para avaliar o projeto podemos fazer uso de dois indicadores interessantes, o **Desempenho dos custos**, nos indica se estamos conseguindo comprir o orçamento e também podemos fazer uso do **Desempenho de prazos** para avaliar se as entregas planejadas puderam ser de fato entregues. Com base nesses recursos custo e prazos podemos avaliar muito bem a viabilidade do projeto.</p> 

![](images/orcamentoTempo.png)
[Clique aqui para ampliar](images/orcamentoTempo.png)


## 6- Referências

PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed - EUA: Project Management Institute, 2013.