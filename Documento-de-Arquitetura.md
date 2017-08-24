### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 22/08/2017 | 1.0 |Abertura do documento | Bruno Dantas |
|23/08/2017|1.1|Tópicos descritos: Finalidade, escopo, visão geral, representação de arquitetura|Bruno Dantas 
                                                                                                 Joao Vitor
                                                                                                 Lucas Gomes
                                                                                                 Martha Dantas|


## Sumário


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

<p align="justify">Imagem 1 - Diagrama do funcionamento do MTV Fonte:</p>[https://pt.slideshare.net/CursosDevcode/fundamentos-dj-45913014](https://pt.slideshare.net/CursosDevcode/fundamentos-dj-45913014)





