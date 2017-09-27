# Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| :---: | :---: | :---: | :---: |
| 22/08/2017 | 0.0 | Abertura do documento | Bruno Dantas |
| 23/08/2017 | 0.1 | Tópicos descritos: finalidade, escopo, visão geral e visão de implementação | Bruno Dantas, João Vitor, Lucas Gomes, Martha Dantas |
| 24/08/2017 | 0.2 | Tópicos descritos: representação de arquitetura, metas e restrições de arquitetura e visão de casos de uso | Bruno Dantas, João Vitor |
| 29/08/2017 | 0.3 | Revisão dos tópicos: 3, 4.1, 4.2, 4.3 e  6.2 | Bruno Dantas, João Vitor, Lucas Gomes, Martha Dantas |
| 04/09/2017 | 0.4 | Revisão dos tópicos: 4 | Lucas Gomes, Paulo Victor |
| 05/09/2017 | 1.0 | Revisão dos tópicos: 4.1, 4.3 | Bruno Dantas, João Vitor |
| 11/09/2017 | 1.1 | Adição do diagrama de pacotes | Victor Alves |
| 26/09/2017 | 2.0 | Atualização do diagrama de caso de uso |João Vitor |
| 27/09/2017 | 2.1 | Atualização do tópico 4.3 | Martha Dantas |



# Sumário

[1. Introdução](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#1-introdu%C3%A7%C3%A3o)<br /><br />
[2. Representação da Arquitetura](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#2-representa%C3%A7%C3%A3o-da-arquitetura)<br /><br />
[3. Metas e Restrições de Arquitetura](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#3-metas-de-arquitetura)<br /><br />
[4. Visão de Casos de Uso](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#4-vis%C3%A3o-de-casos-de-uso)<br /><br />
[5. Visão Lógica](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#5-vis%C3%A3o-l%C3%B3gica)<br /><br />
[6. Visão de Implementação](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#6-vis%C3%A3o-de-implementa%C3%A7%C3%A3o)<br /><br />
[7. Qualidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#8-qualidade)<br /><br />


## 1. Introdução

### 1.1 Finalidade

<p align="justify">Este documento tem como finalidade apresentar uma visão geral da arquitetura utilizada no sistema, através de diversas visões arquiteturais que ilustram os aspectos do sistema.</p>

### 1.2 Escopo

<p align="justify">O projeto tem como objetivo solucionar a ineficiência do sistema de classificação de risco de pacientes. Dito isso, o presente documento trará especificações das arquiteturas utilizadas durante o desenvolvimento do projeto. Serão apresentadas as restrições de arquitetura,  visão de casos de uso, diagrama de classes e especificações de implementação, além de desempenho e qualidade.</p>

### 1.3 Definições, Acrônimos e Abreviações

<p align="justify">Alguns dos acrônimos, definições e abreviações usados neste documento são:</p>

- MTV - Model-Template-View
- MVC - Model-View-Controller
- UC - Caso de Uso

### 1.4 Referências

<p align="justify">Este documento faz referência aos seguintes links e/ou documentos:</p>

-  [Template Documento de Arquitetura - DroidMetronome](https://github.com/DroidFoundry/DroidMetronome/wiki/TEMPLATE-Documento-de-Arquitetura-de-Software)

-  [Template Documento de Arquitetura - UFPR](http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/a_and_d/rup_sad.htm#1.3%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20Definitions,%20Acronyms%20and%20Abbreviations)

-  [Padrões Arquiteturais MVC x Arquitetura do Django](https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padr%C3%B5es-Arquiteturais---MVC-X-Arquitetura-do-Django)

-  [The Django Book](https://djangobook.com/the-django-book/)

### 1.5 Visão Geral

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

## 2. Representação da Arquitetura

### 2.1 Model

A Model é a parte que comunica com o banco de dados. Ela contém os campos e comportamentos essenciais dos dados que você está armazenando.

### 2.2 Template

O Template é basicamente a interface do projeto, como o usuário visualiza.

### 2.3 View

A View é a parte “lógica” do projeto, ela que é responsável pela comunicação entre a Model e o Template.


![fundamentos-de-django-mini-curso-gratuito-2-638](https://user-images.githubusercontent.com/22121504/29645196-4481529c-8852-11e7-90c4-d0bc8bd62193.jpg)

<p align="justify"><strong>Imagem 1 -</strong> Diagrama do funcionamento do MTV. Fonte:</p>

 -  [https://pt.slideshare.net/CursosDevcode/fundamentos-dj-45913014](https://pt.slideshare.net/CursosDevcode/fundamentos-dj-45913014)



## 3. Metas de Arquitetura

O sistema deve possuir uma interface amigável ao usuário para maior facilidade de utilização. Também possui como objetivos uma resposta rápida à entrada do usuário e um alcance do maior percentual de acerto possível sobre a classificação de risco do paciente, além da utilização de um padrão arquitetural que ajuda na manutenibilidade do software.

O sistema será desenvolvido utilizando o framework Django, que possui como base a linguagem de programação Python. Este irá funcionar em um servidor local e por conta disso não necessitará de acesso a internet.

Para o armazenamento dos dados dos pacientes, o software deverá possuir um banco de dados de forma persistente e segura.

## 4. Visão de Casos de Uso

### 4.1 Atores

| Atores | Descrição |
|---|---|
| Administrador| Irá gerenciar o software e efetuar a análise estatística dos prognósticos.|
| Atendente| Será o usuário principal da plataforma, através do qual irá ser possível fazer as classificações de risco, e em casos emergenciais cadastrar pacientes e gerir fila de atendimento. |
| Funcionário| Será responsável pelo cadastro dos pacientes e pela gestão da fila de atendimento. |

### 4.2 Diagrama de Casos de Uso

![diagrama de caso de uso](https://user-images.githubusercontent.com/18130942/30891812-aff6e036-a30b-11e7-8317-1657429d3ed5.png)


<p align="justify"><strong>Imagem 2 -</strong> Diagrama dos Casos de Uso.

### 4.3 Descrição de Casos de Uso

|Caso de Uso|Descrição do caso de Uso|
|---|---|
| UC01: Manter Usuário | Criação, atualização e exclusão de contas do usuário por parte do administrador. Criação e atualização de contas do usuário por parte do recepcionista e funcionário |
| UC02: Manter Paciente | Cadastro  e alteração de cadastro de paciente por parte do recepcionista e funcionário |
| UC03: Classificar o paciente com nível de gravidade | Registro de sintomas do paciente por parte do responsável pela classificação de risco |
| UC04: Visualizar Estatísticas de Prognósticos | Permitir ao Usuário a análise estatística dos prognósticos |
| UC05: Visualizar o Histórico de Prognósticos | Permitir ao Usuário a visualização dos históricos dos prognósticos |

## 5. Visão Lógica

### 5.1 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

### 5.1.1 Classe

![diagrama de classes crp](https://user-images.githubusercontent.com/28573046/30838602-df271c00-a242-11e7-8530-ec427f79ea4b.png)

### 5.1.1 Pacote

![diagrama de pacotes crp](https://user-images.githubusercontent.com/18452377/30777518-7358e104-a092-11e7-83e2-ec88828d56cf.png)

## 6. Visão de Implementação
<p align="justify">A arquitetura a ser utilizada será o MTV, já utilizada no django e possui algumas similaridades com o padrão arquitetural MVC utilizado em outros frameworks, como por exemplo o rails. O MTV separa o projeto estruturalmente em três partes:</p>

<ul>
  <li>Model;</li>
  <li>Template;</li>
  <li>View;</li>
</ul>

### 6.1 Model

<p align="justify">As models do MTV aproximam-se as models do MVC. O framework Django facilita a interação com o banco de dados. Cada classe da model se compara a uma tabela do banco de dados, e as instâncias das classes, representam os registros dessas tabelas. Para a adição de valores ao banco de dados, basta defini-los nas respectivas variáveis. Nessa camada é possível realizar qualquer atividade sobre os dados, tais quais acessar, validar e identificar os comportamentos associados a eles.</p>

### 6.2 Template

<p align="justify">A template do MTV assemelha-se as views do MVC. Nessa camada é realizada toda a interface que o usuário visualiza. Para tal utiliza-se HTML mesclado com Django, CSS além da possibilidade de serem usadas outras linguagens como javascript.</p>

### 6.3 View

<p align="justify">A View do MTV é correspondente a controller do MVC. Ela é responsável por controlar a comunicação entre a model e o template. Ela seleciona quais dados serão enviados a view pela model e as solicitações feitas pelo usuário na view para a model. Também retorna respostas aos usuários como, HTML, XML e outros erros encontrados</p>

## 7. Qualidade

<p align="justify">O framework Django por si é uma ferramenta rica e completa, que através da sua arquitetura (MTV), torna muito simples o desenvolvimento de uma aplicação por conta da independência entre suas camadas e torna fácil a sua manutenção, contando com uma comunidade ativa e operosa.</p>
