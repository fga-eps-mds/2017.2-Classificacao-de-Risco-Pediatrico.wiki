## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|23/08/2017|0.1|Criação do documento, Introdução, Descrição do Projeto, Proposito e Justificativa|Anderson Silva|
|24/08/2017|0.2|Atualização da descrição do projeto, Objetivo, Escopo, Partes Interessadas e Riscos|Marco Kuroiva e Thiago Lima|
|25/08/2017|0.3|Correções pontuais do documento |Jhonatan Alves|
|31/08/2017|0.4|Correções e evolução do documento |Anderson Silva|

# Versão 0.4

## Introdução

Este documento visa apresentar os objetivos gerais do projeto de Classificação de Risco, apresentando um resumo geral de áreas chaves do projeto como todos os stakeholders envolvidos, riscos, restrições e contexto da solução encontrada.   

## Descrição do Projeto

O atual projeto trata-se sistema de classificação de risco de pacientes para atendimento médico rápido e fácil de usar, capaz de se adaptar às queixas do paciente. O sistema será uma aplicação que utilizará como entrada dados de fácil coleta, que necessite da menor quantidade de equipamentos auxiliares possível, adaptando-se, assim, à realidade de muitos hospitais do Brasil. Devido à natureza emergencial de algumas situações, a aplicação deve oferecer um feedback mais rápido possível, para não gerar atrasos no atendimento de pacientes em grave estado. 

## Propósito e Justificativa

O principal método de classificação de risco utilizado atualmente é o método de Manchester, esse método classifica o atendimento por cores. Aos pacientes com patologias mais graves é atribuída a cor vermelha, atendimento imediato; os casos muito urgentes recebem a cor laranja, com um tempo de espera recomendado de dez minutos; os casos urgentes, com a cor amarela, têm um tempo de espera recomendado de 60 minutos. Os pacientes que recebem a cor verde e azul são casos de menor gravidade (pouco ou não urgentes) que, como tal, devem ser atendidos no espaço de duas e quatro horas. 

A Classificação de Risco Pediátrico sugere um método com apenas dois níveis: ambulatorial e não emergencial. Esse método foi proposto pelo Dr. Getúlio de Morato Filho que reconhece que o método de Manchester não é o mais indicado para pediatria, pois sintomas que indicam gravidade em uma criança pode não ser o mesmo para um adulto, existe então uma necessidade da criação de um método para classificar crianças diferente do utilizado para classificação de adultos.

## Objetivos do Projeto

O objetivo do projeto é oferecer uma alternativa viável para a classificação de riscos em hospitais da rede pública e privada. O sistema será capaz de avaliar pacientes e definir uma recomendação do tipo de atendimento que deve ser realizado, e dessa forma, evitar gastos desnecessários com pacientes que não deveriam ser tratados como casos graves e erros na identificação de pacientes que se encontram, de fato, em grave estado.

## Requisitos de Alto Nível

O Classificação de Risco Pediátrico é uma aplicação web, que visa auxiliar enfermeiros na classificação de risco da pediatria. Esse que é um processo complexo inclusive para profissionais mais experientes, o Classificação de Risco Pediátrico apresenta uma alternativa baseada em aprendizado de máquinas para realizar esse processo. Entre os nosso principais requisitos de alto nível podemos citar:  

* Realizar classificações de risco baseadas em sintomas;
* Armazenar estatísticas sobre as classificações e sintomas;
* Automatizar o processo de classificação, sugerindo o estado do paciente. Porém, a decisão deve ser tomada pelo profissional de saúde;
* Utilizar conceitos e algoritmos de Aprendizado de Máquina para otimizar as classificações;

## Lista de Partes Interessadas 

# Cliente
Proponente do tema do projeto

| Nome | Descrição |
|:----:|:------:|
|Dr. Getulio Bernardo Morato Filho| Médico do Esporte e Pediatra|

# Equipe de desenvolvimento
Estudantes da disciplina Métodos de Desenvolvimento de Software (MDS). Esta equipe é responsável pelo desenvolvimento de software proposto seguindo as metodologias estabelecidas pela disciplina. Sendo responsáveis pelos artefatos (documentação e código) referentes a essa área.

|                                   |  Matrícula |        GitHub       |           E-mail           |
|:---------------------------------:|:----------:|:-------------------:|:--------------------------:|
|      Lucas Oliveira      | 15/0137184 |       LGomees       |   lucasgomesjk@gmail.com   |
| Wellingthon Lima         | 15/0152183 |      wdresende      |     wdresende@gmail.com    |
|     João Vitor           | 15/0132590 |      joaovitor3     |    joaovytor0@gmail.com    |
|        Martha Dantas     | 14/0154671 |       MarthaDs      |    marthadntas@gmail.com   |
|       Bruno Dantas       | 15/0120371 | BrunoOliveiraDantas | oliveiradantas96@gmail.com |
|        Victor Gomide     | 15/0150741 |  victoralvesgomide  |   victoragomide@gmail.com  |


# Equipe de Gerência 
Estudantes da disciplina Gestão de Portifólios e Projetos de Software (GPP). Responsável pelo planejamento, monitoramento e controle da execução do projeto.

|                   |  Matrícula |    GitHub   |            E-mail           |
|:-----------------:|:----------:|:-----------:|:---------------------------:|
|   Jhonatan Alves  | 13/0116408 |  jhonalves  |     jhon_fla@hotmail.com    |
|   Marco Kuroiva   | 16/0160464 |   MarcoRLK  | marco.antoniorl10@gmail.com |
| Marcelo Cristiano | 13/0143901 |  marceloabk |    marceloabk@hotmail.com   |
|    Thiago Lima    | 12/1036759 | thiagoslima |   thiagolima.unb@gmail.com  |
|   Anderson Silva  | 14/0130004 | andersonms1 |   andersoonn.ams@gmail.com  |

# Coaches
Monitor da disciplina Gestão de Portfólios e Projetos de Software (GPP). Sua principal função é auxiliar a equipe de gerência.

| Nome | Descrição |
|:----:|:------:|
|Leonardo Arthur|Gestão de Portfólios e Projetos de Software|

# Professores
Professora das disciplinas Métodos de Desenvolvimento de Software e Gestão de Portifólios e Projetos de Software.

| Nome | Descrição |
|:----:|:------:|
|Carla Silva Rocha Aguiar|Gestão de Portfólios e Projetos de Software|

## Resumo Orçamento

|  Recurso               | Valor | 
|:---------------:|:----------------:|
|Recursos Humanos | R$ 28.458,00     |
|Equipamentos     | R$ 55.019,52     |
|Risco (15%)      | R$ 12.521,62     |
|**Total**        |**R$ 95.999,14**  |

[Orçamento completo](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Or%C3%A7amento)

## Riscos

| Risco | Descrição | Plano de Ação |
|:----:|:------:|:------:|
|Desistência de algum aluno| Caso algum aluno da disciplina de GPP ou de MDS desista da disciplina | Realocar todas as atividades do aluno desistente para o resto do grupo, distribuindo-as de forma igualitária|
|Novas tecnologias| O fato de que muitos alunos lidarão com tecnologias fora de seus domínios | Utilizar Dojôs e treinamentos, planejar horas para estudo e entrar em contato com outro membro da equipe, coach ou professor(a) |
|Problemas com infraestrutura| Caso algum membro tenha problemas com acesso à internet ou com o dispositivo de trabalho| Enquanto o problema não for resolvido, procurar acesso na casa de familiares ou na própria universidade e utilizar equipamentos de terceiros |
|Divergências de opiniões|Não for encontrado um consenso para realizar determinada atividade | Realizar votação entre membros para definir qual solução deve ser adotada|
|Tempo perdido em reuniões debatendo assuntos| Tempo excessivo gasto para chegar a um consenso no desenvolvimento de tarefas| Elaborar uma pauta com todos as decisões que devem ser tomadas e definir um tempo máximo para sua realização |

## Resumo do Cronograma de Marcos

O resumo do cronograma mostra os principais marcos do projeto. Indica sua data e atividade chave. O cronograma também deixa claro que o projeto tem duração de 17 semanas.

Início do projeto (07/08/2017): O projeto teve início do primeiro dia de aula do segundo semestre de 2017.

Release 1 (28/09/2017): Primeira entrega do produto, onde será apresentado o planejamento e funcionalidades iniciais.

Release 2 (14/12/2017): Entrega final, onde será apresentado tudo que foi planejado e desenvolvido.
 