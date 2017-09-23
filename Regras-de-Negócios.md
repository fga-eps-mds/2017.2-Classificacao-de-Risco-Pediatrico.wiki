# Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| :---: | :---: | :---: | :---: |
| 30/08/2017 | 0.1 |Criação do Documento | Victor Alves |
|30/08/2017|0.1|Tópicos descritos: Finalidade, escopo, visão geral, Visão de implementação |Bruno Dantas, João Vitor, Lucas Gomes, Martha Dantas|
| 23/09/2017 | 0.3 | Estruturação do Documento| Victor Alves, Martha Dantas|
                                                                                            
# Sumário

[1. Introdução](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Regras-de-Neg%C3%B3cios#1-introdu%C3%A7%C3%A3o)<br /><br />
- [1.1 Finalidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Regras-de-Neg%C3%B3cios#11-finalidade)<br /><br />
- [- 1.2 Escopo](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Regras-de-Neg%C3%B3cios#12-escopo)<br /><br />
[2. Definições](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Regras-de-Neg%C3%B3cios#2-representa%C3%A7%C3%A3o-da-arquitetura)<br /><br />
- [2.1 [RN01]](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Regras-de-Neg%C3%B3cios#2-representa%C3%A7%C3%A3o-da-arquitetura)<br /><br />
- [2.2 [RN02]](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Regras-de-Neg%C3%B3cios#22-rn02)<br /><br />
- [2.3 [RN03]](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Regras-de-Neg%C3%B3cios#23-rn03)<br /><br />


## 1. Introdução

### 1.1 Finalidade

<p align="justify">Este documento busca definir as Regras de Negócio do software em questão, isto é, as premissas, restrições, e a maneira como o sistema atenderá as necessidades e exigências.</p>

### 1.2 Escopo

<p align="justify">As Regras de Negócio tratadas neste documento estão relacionadas ao projeto de classificação de risco na área pediátrica. Elas afetam as equipes de gestão, desenvolvimento e análise, que irão criar o software de fato, e os médicos, enfermeiros e outros usuários do hospital, que irão utilizá-lo.</p>

## 2. Representação da Arquitetura

### 2.1 [RN01]

| **Nome do Campo** | **Formato** | **Obrigatoriedade** |
| :---: | :---: | :---: |
| Nome de Usuário | Texto com no máximo 100 caracteres |Sim |
|E-mail|Texto com no máximo 50 caracteres|Sim |
| Senha | Texto com no máximo 20 caracteres | Sim|
| Confirmar Senha | Texto com no máximo 20 caracteres | Sim|
| Data de Nascimento | Texto com no máximo 20 caracteres | Sim|
| ID | Texto com no máximo 20 caracteres | Sim|
| CEP | Texto com no máximo 20 caracteres | Sim|
| Cidade | Texto com no máximo 20 caracteres | Sim|
| Rua | Texto com no máximo 20 caracteres | Sim|
| Complemento | Texto com no máximo 20 caracteres | Sim|
| Função | Texto com no máximo 20 caracteres | Sim|

### 2.2 [RN02]

| **Nome do Campo** | **Formato** | **Obrigatoriedade** |
| :---: | :---: | :---: |
|E-mail|Texto com no máximo 50 caracteres|Sim |
| Senha | Texto com no máximo 20 caracteres | Sim|


### 2.3 [RN03]

| **Nome do Campo** | **Formato** | **Obrigatoriedade** |
| :---: | :---: | :---: |
|Botão|Caixa de seleção entre “Sim” e “Não”|Sim |
| Caixa de Comentário | Texto com no máximo 1000 caracteres | Não|
