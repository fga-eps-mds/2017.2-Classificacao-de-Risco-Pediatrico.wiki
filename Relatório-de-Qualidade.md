|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:----------------------:|
|25/09/2017|0.1|Definição do template e parte teórica|Marco Kuroiva|
|26/09/2017|1.0|Primeiro ciclo de coleta de métricas|Marco Kuroiva|


# 1 - Introdução
<p align="justify">Este documento é resultado do [Plano de Gerenciamento de Qualidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Plano-de-Gerenciamento-de-Qualidade) e visa a interpretação dos indicadores das métricas definidas no documento do [GQM](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/GQM).</p>

# 2 - Indicadores
## 2.1 - Cobertura de Testes

![test_cov1](images/test_cov1.png)


<p align="justify">A cobertura de testes mínima planejada para a Primeira Release é de 30%, portanto podemos considerar os resultados desta métrica satisfatórios até o momento deste ciclo de coleta.</p>

## 2.2 - Complexidade Ciclomática

![cc1](images/cc1.png)
![cc1.1](images/cc1.1.png)

<p align="justify">Segundo a documentação da ferramenta Radon, o ranking "A" significa baixo risco, com complexidade entre 1 e 5. Com podemos observar, a complexidade ciclomática se manteve em níveis aceitáveis e não justificará uma refatoração na próxima sprint.</p>

## 2.3 - Violações à folha de estilo

![flake8_1](images/flake8_1.png)

<p align="justify">Por ter sido mantida com rigorosidade, todas as violações à folha de estilo foram resolvidas durante a fase de desenvolvimento, significando que, a equipe adotou obedeceu a folha de estilo. Portanto, de acordo com o Plano de Gerenciamento cd Qualidade, esta métrica se encontra satisfatória até este ciclo de coleta.</p>

## 2.4 - Comentários por linha de código

![comments_models1.png](images/comment_models1.png)

<p align="justify">Como podemos observar, no arquivo apps/users/models.py, não existe nenhuma linha de comentários, sendo assim. Este arquivo representa uma parte do código onde a prática de comentários precisa ser incentivada.</p>

![comments_views1](images/comment_views1.png)

<p align="justify">O arquivo apps/users/views.py possui um número aceitável de comentários, representando, um valor que representa 11% do total de linhas.</p>


## 2.5 - Duplicidade de Código

<p align="justify">De acordo com o CodeCLimate, que pussui "Mass" como unidade indicadora de duplicidade de código e define 32 como tolerância, existem algumas Issues no projeto provocadas por esta métrica. Observe abaixo:</p>

![dup_1](images/dup_1.png)

# 3 - Conclusões

<p align="justify"> Considerando que esta foi apenas o primeiro ciclo de coletas, ele serve como base para se ter noção da maneira com que a organização trabalha e contribui para a tomada de decisões e plano de ações nas próximas iterações, com o objetivo de melhora nos indicadores.</p>
