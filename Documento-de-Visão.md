# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  20/08/2017  | 1.0 | Abertura do documento | Bruno Dantas, Martha Dantas, João Vitor, Wellingthon Lima, Paulo Lopes, Victor Gomide|
|  21/08/2017  | 1.1 | Adição dos tópicos 3.7 em diante |Bruno Dantas, Martha Dantas, João Vitor, Wellingthon Lima, Paulo Lopes|
|  22/08/2017  | 1.2 | Adição do índice e Implementação do documento no Git | Lucas Oliveira |
|  24/08/2017  | 1.3 | Revisão de tópicos 1.2, 1.3, 3.7, 4.3 | Lucas Oliveira, Bruno Dantas, João Vitor |
|  24/08/2017  | 1.4 | Revisão de tópicos 1.1, 1.5, 2.2, 3.3, 3.4.3, 4.3  | Lucas Oliveira, Bruno Dantas, João Vitor, Martha Dantas  |
|  04/09/2017  | 1.5 | Revisão de tópicos 1.1, 1.3, 2.1, 3.2, 3.5.1, 3.5.3, 5.1 | Bruno Dantas, João Vitor, Martha |
# Sumário

[1. Introdução](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Vis%C3%A3o#1-introdu%C3%A7%C3%A3o)<br /><br />
[2. Posicionamento](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Vis%C3%A3o#2-posicionamento)<br /><br />
[3. Descrição dos Envolvidos e dos Usuários](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Vis%C3%A3o#3-descri%C3%A7%C3%A3o-dos-envolvidos-e-dos-usu%C3%A1rios)<br /><br />
[4. Visão Geral do Produto](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Vis%C3%A3o#4-vis%C3%A3o-geral-do-produto)<br /><br />
[5. Recursos do Produto](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Vis%C3%A3o#5-recursos-do-produto)<br /><br />


## 1. Introdução

### 1.1 Finalidade

<p align="justify">Este documento tem como finalidade fornecer uma visão ampla e estruturada dos objetivos e características do projeto CRP(Classificação de Risco Pediátrico). </p>

### 1.2 Escopo

<p align="justify">O projeto busca melhorar a eficiência da atual classificação de risco do Hospital Materno-Infantil de Brasília, por meio de uma solução em software que viabiliza um maior controle e organização na classificação.</p>
<p align="justify">O software terá como função classificar os pacientes em estados grave ou não grave, recomendando o local mais apropriado para o atendimento, de acordo com os sintomas verificados pelos responsáveis pela triagem.</p>
<p align="justify">Para a realização dessa funcionalidade de classificação de risco de pacientes, irá ser utilizado aprendizado de máquina. Os dados serão inseridos e a máquina será treinada de certo modo a realizar a classificação dos pacientes.</p>

### 1.3 Definições, Acrônimos e Abreviações

CRP - Classificação de Risco Pediatrico

HMIB - Hospital Materno-Infantil de Brasília

DF - Distrito Federal

MDS - Métodos de Desenvolvimento de Software

GPP - Gestão de Portfólios e Projetos de Software

### 1.4 Referências
[Template do Documento de Visão](http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_vision.htm)

### 1.5 Visão Geral
O presente documento trará uma explicação clara e breve sobre a viabilidade e motivações da realização do projeto, abordando as principais características, bem como suas funcionalidades e os benefícios que ele trará tanto para o hospital quanto para os pacientes.

Para tal, está organizado na forma de tópicos para um melhor entendimento, a começar pela contextualização do problema, seguido dos envolvidos e finalizando com as principais funcionalidades.

O produto visa aumentar a eficiência do atual sistema de classificação de risco por meio de uma solução de software, que a deixe mais interativa e automatizada utilizando conceitos de aprendizado de máquina.

## 2. Posicionamento
### 2.1 Oportunidade de Negócios

O sistema de classificação de risco pediátrica atual do HMIB acaba por prejudicar o atendimento aos pacientes, por não possuir uma identificação adequada da gravidade de sua situação, direcionando-o a um local indevido e/ou desnecessário.

Por se tratarem de pacientes pediátricos, a otimização do tempo é ainda mais crucial, visto a vulnerabilidade destes. O tempo perdido com a classificação de risco inadequada poderia ser utilizado na melhoria do atendimento das crianças. E ainda seria possível disponibilizar pessoal qualificado para outras funções pertinentes, exemplo é a alocação de enfermeiros para atender os leitos do hospital. Portanto, considerando o cenário atual na saúde pública do DF, torna-se indispensável tal otimização.

Diante dos fatos apresentados, é proposto o projeto, que baseia-se em dados prévios de prognósticos médicos para auxiliar o responsável no direcionamento do atendimento dos pacientes. 

### 2.2 Instrução do Problema
<table>
  <tr><th> O problema de         </th><td>ineficiência do sistema de classificação de risco</td></tr>
  <tr><th> afeta                 </th><td>pacientes de pediatria, médicos e profissionais do HMIB</td></tr>
  <tr><th> cujo impacto é        </th><td>comprometimento na qualidade do atendimento aos pacientes</td></tr>
  <tr><th> uma boa solução seria </th><td>Solução computacional que realize uma maior automatização  do atual sistema de classificação de risco </td></tr>
</table>

### 2.3 Sentença de Posição do Produto
<table>
  <tr><th> para                  </th><td>equipe pediátrica do HMIB</td></tr>
  <tr><th> que                   </th><td>necessitam de um sistema de classificação de risco mais eficiente</td></tr>
  <tr><th> o [projeto]           </th><td>é uma aplicação web</td></tr>
  <tr><th> que                   </th><td>automatiza a classificação de risco e a torna mais intuitiva</td></tr>
  <tr><th> diferente do          </th><td>método utilizado atualmente no hospital, que não é o ideal para o contexto pediátrico e não é tão claro quanto às medidas a serem tomadas</td></tr>
  <tr><th> nosso produto         </th><td>traz uma semi-automatização para o processo de triagem</td></tr>
</table>

## 3. Descrição dos Envolvidos e dos Usuários
### 3.1 Resumo dos Envolvidos

|    Nome    |  Descrição |    Responsabilidade    |
|:----------:|:----------:|:----------------------:|
|Equipe de desenvolvimento|Estudantes da Universidade de Brasília da disciplina de MDS|Desenvolver e implementar o software|
|Equipe de gestão do projeto|Estudantes da Universidade de Brasília da disciplina de GPP|Gerir a equipe de desenvolvimento apontando as melhores soluções|
|Equipe de avaliação e suporte|Professora e _Coaches_ das disciplinas GPP e MDS|Auxiliar as equipes durante a realização do projeto|
|Cliente|Dr. Getúlio Morato|Disponibilizar dados sobre como é realizada a triagem|

### 3.2 Resumo dos Usuários
|          Nome          |       Descrição       |    Responsabilidade    |
|:----------------------:|:---------------------:|:----------------------:|
| Atendente | Enfermeiro, médico ou técnicos de enfermagem do hospital | Entrar com os sintomas do paciente no sistema, e, baseado na gravidade obtida, decidir o melhor direcionamento |
| Administrador | Enfermeiro, médico ou outro funcionário do hospital | Modificar e atualizar o sistema quando necessário, referente a mudanças no hospital, no quadro do paciente, entre outros fatores |
| Recepcionista | Funcionário designado do HMIB | Realizar o primeiro atendimento ao paciente e cadastrar suas informações no CRP. |

### 3.3 Ambiente do Usuário

O usuário irá utilizar a aplicação, por meio de um computador,  em um servidor local dentro do próprio hospital e por conta disso não necessita de acesso a internet. 

### 3.4 Perfis dos Envolvidos

#### 3.4.1 Equipe de Desenvolvimento
<table>
  <tr><th> Representantes        </th><td>Bruno Oliveira Dantas<br />
                                          João Vitor Ramos de Souza<br /> 
                                          Lucas Gomes de Oliveira<br /> 
                                          Martha Dantas Silva<br />
                                          Paulo Victor de Menezes Lopes<br />
                                          Victor Alves Gomide<br />
                                          Wellingthon Diego Resende de Lima
                                       </td></tr>
  <tr><th> Descrição             </th><td>Desenvolvedores</td></tr>
  <tr><th> Tipo                  </th><td>Estudantes da Universidade de Brasília da disciplina de MDS</td></tr>
  <tr><th> Responsabilidades     </th><td>Desenvolver, testar e implementar o projeto</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Entrega de um software de qualidade dentro do prazo, que atenda as necessidades do cliente</td></tr>
  <tr><th> Envolvimento          </th><td>Alto</td></tr>
  <tr><th> Comentários/Problemas </th><td>Falta de conhecimento da tecnologia</td></tr>
</table>

#### 3.4.2 Equipe de Gestão do Projeto
<table>
  <tr><th> Representantes        </th><td>Anderson Silva<br />
                                          Jhonatan Alves<br /> 
                                          Marcelo Cristiano<br /> 
                                          Marco Kuroiva<br />
                                          Thiago Lima<br />
                                       </td></tr>
  <tr><th> Descrição             </th><td>Gestores do projeto</td></tr>
  <tr><th> Tipo                  </th><td>Estudantes da Universidade de Brasília da disciplina de GPP</td></tr>
  <tr><th> Responsabilidades     </th><td>Gerenciamento do Projeto. Estabelecimento de prazos, metas e organização da equipe</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Estipular prazos, metas e organizarem a equipe, objetivando atingir máxima produtividade</td></tr>
  <tr><th> Envolvimento          </th><td>Alto</td></tr>
  <tr><th> Comentários/Problemas </th><td>Falta de conhecimento da tecnologia</td></tr>
</table>

#### 3.4.3 Equipe de Avaliação e Suporte
<table>
  <tr><th> Representantes        </th><td>Dra. Carla Rocha<br />
                                          Coaches de GPP<br /> 
                                          Coaches de MDS<br /> 
                                       </td></tr>
  <tr><th> Descrição             </th><td>Equipe de avaliação e direcionamento das equipes de gestão e de desenvolvimento do projeto</td></tr>
  <tr><th> Tipo                  </th><td>Professora e Coaches das disciplinas GPP e MDS da Universidade de Brasília
</td></tr>
  <tr><th> Responsabilidades     </th><td>Orientar e avaliar todo o andamento do projeto</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Entrega de um produto de qualidade ao cliente</td></tr>
  <tr><th> Envolvimento          </th><td>Médio</td></tr>
  <tr><th> Comentários/Problemas </th><td>Possível falha de comunicação entre o time e a equipe de avaliadores</td></tr>
</table>

### 3.5 Perfis dos Usuários
#### 3.5.1 Responsável pela Triagem
<table>
  <tr><th> Representantes        </th><td>Enfermeiro, médico ou outro funcionário do hospital</td></tr>
  <tr><th> Descrição             </th><td>Utilizadores do sistema</td></tr>
  <tr><th> Tipo                  </th><td>Funcionário apto a identificar os sintomas para usar adequadamente o sistema</td></tr>
  <tr><th> Responsabilidades     </th><td>Entrar com os sintomas do paciente no sistema, e, baseado na gravidade obtida, decidir o melhor direcionamento para ele</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Identificar adequadamente os sintomas e saber usar o sistema</td></tr>
  <tr><th> Envolvimento          </th><td>Alto</td></tr>
  <tr><th> Comentários/Problemas </th><td>Falta de conhecimento da nova tecnologia</td></tr>
</table>

#### 3.5.2 Administrador
<table>
  <tr><th> Representantes        </th><td>Enfermeiro, médico ou outro funcionário do hospital</td></tr>
  <tr><th> Descrição             </th><td>Mantém o sistema atualizado</td></tr>
  <tr><th> Tipo                  </th><td>Funcionário apto na utilização do sistema</td></tr>
  <tr><th> Responsabilidades     </th><td>Modificar e atualizar o sistema quando necessário, referente a mudanças no hospital, no quadro do paciente, entre outros fatores</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Ter aptidão na manutenção do sistema</td></tr>
  <tr><th> Envolvimento          </th><td>Médio</td></tr>
  <tr><th> Comentários/Problemas </th><td>Falta de conhecimento da nova tecnologia</td></tr>
</table>

#### 3.5.2 Administrador
<table>
  <tr><th> Representantes        </th><td>Funcionário do HMIB designado para a função.</td></tr>
  <tr><th> Descrição             </th><td>Cadastrar os pacientes.</td></tr>
  <tr><th> Tipo                  </th><td>Funcionário do HMIB.</td></tr>
  <tr><th> Responsabilidades     </th><td>Recolher as informações cadastrais dos pacientes</td></tr>
  <tr><th> Critérios de Sucesso  </th><td>Cadastrar todos os dados do paciente de forma correta.</td></tr>
  <tr><th> Envolvimento          </th><td>Médio</td></tr>
  <tr><th> Comentários/Problemas </th><td>Falta de conhecimento da nova tecnologia</td></tr>
</table>

### 3.6 Principais Necessidades dos Usuários ou dos Envolvidos
|      Necessidade      |   Prioridade    |  Preocupações  |  Solução Atual  |  Solução Proposta  |
|:---------------------:|:---------------:|:--------------:|:---------------:|:------------------:|
|Classificar de forma adequada os pacientes a serem atendidos|Simplicidade, velocidade e eficiência|Sistema de fácil manejo  que realize a classificação de maneira confiável e evidente|Separação por cores dos pacientes em 5 categorias|Sistema de classificação mais inteligente, guiada por uma árvore de decisões pré configurada|

### 3.7 Alternativas e Concorrência
O atual sistema de triagem dos hospitais classifica os pacientes por cores, que definem a gravidade da situação desses. Normalmente, essa classificação é feita por algum enfermeiro do hospital, seguindo o método de triagem de Manchester, mas de uma forma não automatizada e por muitas vezes equivocada.

## 4. Visão Geral do Produto
### 4.1 Perspectiva do Produto
O produto oferece uma aplicação web com o intuito de melhorar o atual sistema de classificação de risco. O responsável pela classificação informará à aplicação os sintomas do paciente e como saída seria informado a classificação do risco desse , além da sugestão de encaminhamento para o atendimento. 

### 4.2 Resumo dos Recursos
|      Benefício para o Cliente      |   Recurso de Suporte    |
|:----------------------------------:|:-----------------------:|
|Automatização e auxílio na classificação de risco do paciente durante a triagem|O software, com base nas informações dos sintomas do paciente, irá classificar a situação do mesmo em grave e não grave|

### 4.3 Licenciamento e Instalação
O software é distribuído sob a licença MIT, que concede permissão gratuita para qualquer pessoa que obtenha o software, sendo possível modificar, copiar, publicar. Para mais informações acesse: [licença MIT](https://mit-license.org/). 

## 5. Recursos do Produto
### 5.1 Manter Administrador e responsável da triagem
O sistema irá manter cadastrado o administrador e os responsáveis pelas triagens.

### 5.2 Classificar Pacientes
O sistema irá classificar os pacientes, de acordo com a situação, seguindo uma árvore de decisões pré cadastrada pelo administrador.




