### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
|  |  |  |  |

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

- -- [https://github.com/DroidFoundry/DroidMetronome/wiki/TEMPLATE-Documento-de-Arquitetura-de-Software](https://github.com/DroidFoundry/DroidMetronome/wiki/TEMPLATE-Documento-de-Arquitetura-de-Software)

- -- [https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padr%C3%B5es-Arquiteturais---MVC-X-Arquitetura-do-Django](https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padr%C3%B5es-Arquiteturais---MVC-X-Arquitetura-do-Django)

- -- [https://djangobook.com/the-django-book/](https://djangobook.com/the-django-book/)

- Template

- -- [http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/a_and_d/rup_sad.htm#1.3%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20Definitions,%20Acronyms%20and%20Abbreviations](http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/a_and_d/rup_sad.htm#1.3%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20Definitions,%20Acronyms%20and%20Abbreviations)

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

