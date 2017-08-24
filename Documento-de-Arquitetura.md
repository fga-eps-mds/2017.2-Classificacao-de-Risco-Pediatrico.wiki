### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 22/08/2017 | 1.0 |Abertura do documento | Bruno Dantas |
|23/08/2017|1.1|Tópicos descritos: Finalidade, escopo, visão geral, representação de arquitetura|Bruno Dantas, João Vitor, Lucas Gomes, Martha Dantas|
                                                                                              
# Sumário

[1. Introdução](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura/_edit/_edit#1-introdu%C3%A7%C3%A3o)<br /><br />
[2. Representação da Arquitetura](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura/_edit/_edit#2-representa%C3%A7%C3%A3o-da-arquitetura)<br /><br />
[3. Metas e Restrições de Arquitetura](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura/_edit/_edit#3-metas-e-retri%C3%O7%C3%O3es-de-arquitetura)<br /><br />
[4. Visão de Casos de Uso](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura/_edit/_edit#4-vis%C3%A7%C3%A3o-casos-de-uso)<br /><br />
[5. Visão Lógica](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura/_edit/_edit#5-vis%C3%A7%C3%A3o-l%C3%O1gica)<br /><br />
[6. Visão de Implementação](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura/_edit/_edit#6-vis%C3%A7%C3%A3o-de-implementa%C3%A7%C3%A3o)<br /><br />
[7. Tamanho e Desempenho](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura/_edit/_edit#7-tamanho-e-desempenho)<br /><br />
[8. Qualidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura/_edit/_edit#8-qualidade)<br /><br />



# 1. Introdução

## 1.1 Finalidade

<p align="justify">Este documento tem como finalidade apresentar uma visão geral da arquitetura utilizada no sistema, através de diversas visões arquiteturais que ilustram os aspectos do sistema.</p>

## 1.2 Escopo

<p align="justify">O projeto tem como objetivo solucionar a ineficiência do sistema de classificação de risco de pacientes. Dito isso, o presente documento trará especificações das arquiteturas utilizadas durante o desenvolvimento do projeto. Será apresentado às restrições da arquitetura,  visão de casos de uso, diagrama de classe, especificações de implementação, além de desempenho e qualidade.</p>

## 1.3 Definições, Acrônimos e Abreviações

<p align="justify">Alguns dos acrônimos, definições e abreviações usados neste documento são:</p>

- MTV - Model, template, view.
- MVC - Model, view, controller.

## 1.4 Referências

<p align="justify">Este documento faz referência aos seguintes links e/ou documentos:</p>

-  [https://github.com/DroidFoundry/DroidMetronome/wiki/TEMPLATE-Documento-de-Arquitetura-de-Software](https://github.com/DroidFoundry/DroidMetronome/wiki/TEMPLATE-Documento-de-Arquitetura-de-Software)

-  [https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padr%C3%B5es-Arquiteturais---MVC-X-Arquitetura-do-Django](https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padr%C3%B5es-Arquiteturais---MVC-X-Arquitetura-do-Django)

-  [https://djangobook.com/the-django-book/](https://djangobook.com/the-django-book/)

- [http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/a_and_d/rup_sad.htm#1.3%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20Definitions,%20Acronyms%20and%20Abbreviations](http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/a_and_d/rup_sad.htm#1.3%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20Definitions,%20Acronyms%20and%20Abbreviations)

## 1.5 Visão Geral

<p align="justify">Este documento traz de maneira detalhada e ordenada as soluções desenvolvidas bem como as arquiteturas necessárias para tal, na seguinte ordem:</p>

<ul>
  <li>Representação de Arquitetura</li>
  <li>Metas e Restrição de Arquitetura</li>
  <li>Visão de Casos de Uso</li>
  <li>Visão Lógica</li>
  <li>Visão de Implementação</li>
  <li>Tamanho e Desempenho</li>
  <li>Qualidade</li>
</ul>

# 2. Representação da Arquitetura

<p align="justify">A arquitetura a ser utilizada será o MTV, já utilizada no django e possui algumas similaridades com o padrão arquitetural MVC utilizado em outros frameworks, como por exemplo o rails. O MTV separa o projeto estruturalmente em três partes:</p>

<ul>
  <li>Model;</li>
  <li>Template;</li>
  <li>View;</li>
</ul>

![fundamentos-de-django-mini-curso-gratuito-2-638](https://user-images.githubusercontent.com/22121504/29645196-4481529c-8852-11e7-90c4-d0bc8bd62193.jpg)

<p align="justify"><strong>Imagem 1 -</strong> Diagrama do funcionamento do MTV Fonte:</p>

 -  [https://pt.slideshare.net/CursosDevcode/fundamentos-dj-45913014](https://pt.slideshare.net/CursosDevcode/fundamentos-dj-45913014)

## 2.1 Model

<p align="justify">As models do MTV aproximam-se as models do MVC. O framework Django facilita a interação com o banco de dados. Cada classe da model se compara a uma tabela do banco de dados, e as instâncias das classes, representam os registros dessas tabelas. Para a adição de valores ao banco de dados, basta defini-los nas respectivas variáveis. Nessa camada é possível realizar qualquer atividade sobre os dados. Tais quais acessá-los, validá-los e os comportamentos associados a eles além das relações entre os dados.</p>

## 2.2 Template

<p align="justify">O template do MTV assemelha-se as views do MVC. Nessa camada é realizada toda a interface que o usuário visualiza. Para tal utiliza-se HTML mesclado com Django, CSS além da possibilidade de serem usadas outras linguagens como javascript.</p>

## 2.3 View

<p align="justify">A View do MTV é correspondente a controller do MVC. Ela é responsável por controlar a comunicação entre a model e o template. Ela seleciona quais dados serão enviados a view pela model e as solicitações feitas pelo usuário na view para a model. Também retorna respostas aos usuários como, HTML, XML e outros erros encontrados</p>

# 3. Metas de Arquitetura

| <strong>Metas</strong> |   |
| --- | --- |
| <strong>Restrições de Arquitetura</strong>|  |

# 4. Visão de Casos de Uso

# 5. Visão Lógica

# 6. Visão de Implementação

# 7. Tamanho e Desempenho

# 8. Qualidade

<p align="justify">O framework Django por si é uma ferramenta rica e completa, que através da sua arquitetura (MTV), torna muito simples o desenvolvimento de uma aplicação por conta da independência entre suas camadas e torna fácil a sua manutenção, contando com uma comunidade ativa e operosa.</p>





