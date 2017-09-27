# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  23/08/2017  | 0.1 | Abertura do documento | Diego Resende, Victor Alves  |
|  24/08/2017  | 0.2 | Adição dos casos de uso | Diego Resende, Victor Alves |
|  26/08/2017  | 0.3 | Revisão e alteração dos casos de uso | Diego Resende, Martha Dantas, Jhonatan Alves |
|  29/08/2017  | 0.4 | Revisão e modificações simples no documento | Victor Alves |
|  30/08/2017  | 0.5 | Revisão e modificações dos tópicos: UC02 e UC03 | Bruno Dantas, João Vitor |
|  31/08/2017  | 0.6 | Adição do caso de uso UC04 e modificações dos tópicos: UC02 e UC03 | Diego Resende, Marco Kuroiva, Paulo Victor, Victor Alves |
|  04/09/2017  | 0.7 | Inclusão do novo caso de uso (UC02) e revisão dos tópicos. | Diego Resende, Lucas Gomes, Paulo Victor |
|  05/09/2017  | 0.8 | Atualização do documento | Diego Resende, Martha Dantas, João Vitor, Bruno Dantas, Victor Alves |
|  26/09/2017  | 0.9 | Atualização do documento | João Vitor |
|  27/09/2017  | 1.0 | Revisão do documento | Vitor Alves e Martha Dantas |

## Índice
<ol>
  <li>UC01 - Manter Usuário.</li>
  <li>UC02 - Manter Paciente.</li>
  <li>UC03 - Classificar o Paciente com Nível de Gravidade.</li>
  <li>UC04 - Visualizar Estatísticas de Prognósticos.</li>
  <li>UC05 - Visualizar Histórico de Prognósticos.</li>
</ol>

## 1. UC01 - Manter Usuário
### 1.1 Descrição
Este caso de uso refere-se à criação e atualização de uma conta pessoal por cada usuário. Também refere-se à atualização e exclusão de qualquer conta por parte do administrador.

### 1.2 Ator Principal
Usuário (administrador, atendente ou recepcionista).

### 1.3 Condições prévias
- Não se aplica.

### 2. Fluxo de Eventos
#### 2.1 Fluxo Básico
<ol>
  <li>O ator seleciona a opção de cadastro [FA01 (login ao invés de cadastro), FA02 (funções do admin)].</li>
  <li>O sistema exibe opções de cadastro para cada tipo de usuário.</li>
  <li>O ator seleciona um dos tipos de cadastro.</li>
  <li>O sistema exibe a página de cadastro referente ao tipo de usuário escolhido.</li>
  <li>O ator preenche os campos com os dados: nome, e-mail, id, senha, confirmação de senha, uf, cidade, bairro, rua, conjunto e número [FA03 (cancelamento do cadastro)]. </li>
  <li>O ator seleciona a opção “Cadastrar”.</li>
  <li>O sistema valida os campos preenchidos [FE01 (dados não preenchidos), FE02 (dados inválidos)].</li>
  <li>O sistema exibe uma mensagem de sucesso no cadastro.</li>
  <li>O sistema exibe a página inicial (login).</li>
</ol>

#### 2.2 Fluxos Alternativos
##### [FA01] O administrador remove usuários.
<ol>
  <li>O administrador seleciona a opção “Remover Usuário”.</li>
  <li>O administrador escolhe o usuário a ser excluído.</li>
  <li>O sistema exibe a mensagem “usuário removido com sucesso.”</li>  
</ol>

##### [FA02] O ator cancela o cadastro.
<ol>
  <li>O ator seleciona a opção “Cancelar Cadastro”.</li>
  <li>O sistema exibe a página de login.</li>
  <li>O cadastro é cancelado com sucesso.</li>
</ol>

##### [FA03] O ator altera seus dados cadastrais.
<ol>
  <li>O ator seleciona a opção “Alterar Dados”.</li>
  <li>O sistema exibe a página de atualização de dados.</li>
  <li>O ator altera os dados desejados.</li>
  <li>O ator seleciona a opção “Confirmar”.</li>
  <li>O sistema valida os novos dados [FE01].</li>
  <li>O sistema exibe a página de administrador.</li>
  <li>Os dados são alterados com sucesso.</li>
</ol>

#### 2.3. Fluxos de Exceção
##### [FE01] O campos são preenchidos de forma incorreta.
<ol>
  <li>O sistema exibe uma mensagem de erro.</li>
</ol>

##### [FE02] A senha está inválida ou nula.
<ol>
  <li>O sistema exibe a mensagem “Senha inválida ou nula.”.</li>
</ol>

##### [FE03] A confirmação de senha não confere com a senha inserida anteriormente.
<ol>
  <li>O sistema exibe a mensagem “A confirmação de senha não confere.”.</li>
</ol>

### 3. Regras de Negócio
#### 3.1. Dados de Preenchimento de Cadastro

| Campo | Formato | Obrigatoriedade | Domínio |
|:-----:|:-------:|:---------------:|:-------:|
| ID do Usuário | Inteiro | Sim | - |
| Nome do Usuário | String | Sim | - |
| Senha | String | Sim | - |
| E-mail corporativo | String | Sim | - |

### 4. Condições Posteriores
A nova conta de usuário estar cadastrada no sistema.




## 1. UC02 - Manter Paciente
### 1.1 Descrição
Com este caso de uso ocorre o gerenciamento, isto é, criação e atualização das contas dos pacientes por parte do recepcionista e do atendente.

### 1.2 Ator Principal
Atendente e recepcionista.

### 1.3 Condições prévias
O Ator estar logado no sistema.

### 2. Fluxo de Eventos
#### 2.1 Fluxo Básico
<ol>
  <li>O ator seleciona a opção de cadastro de pacientes[FA02].</li>
  <li>O sistema exibe a página de cadastro.</li>
  <li>O ator preenche os campos com os dados: matrícula, nome do usuário, e-mail corporativo.</li>
  <li>O ator seleciona a opção “Confirmar” [FA01].</li>
  <li>O sistema valida os campos preenchidos [FA03][FE01].</li>
  <li>O sistema exibe a mensagem “Cadastro efetuado com sucesso”.</li>
  <li>O paciente é colocado na fila.</li>
  <li>O sistema exibe a fila.</li>
</ol>

#### 2.2 Fluxos Alternativos
##### [FA01] O ator cancela o cadastro.
<ol>
  <li>O ator seleciona a opção “Cancelar Cadastro”.</li>
  <li>O sistema exibe a página de gerenciamento de filas.</li>
  <li>O cadastro é cancelado com sucesso.</li>  
</ol>

##### [FA02] O ator altera os dados cadastrais do paciente.
<ol>
  <li>O ator seleciona a opção “Alterar Dados”.</li>
  <li>O sistema exibe a página de atualização de dados.</li>
  <li>O ator altera os dados desejados.</li>
  <li>O ator seleciona a opção “Confirmar”[FE01].</li>
  <li>O sistema valida os novos dados.</li>
  <li>Os dados são alterados com sucesso.</li>
  <li>O sistema exibe a página do ator.</li>
</ol>

##### [FA03] O funcionário cancela alteração de dados cadastrais do paciente.
<ol>
  <li>O funcionário seleciona a opção “Cancelar”.</li>
  <li>O sistema exibe a página do paciente.</li>
  <li>Os dados não sao alterados e a operação é  cancelada com sucesso.</li>
</ol>

##### [FA04] O paciente já está cadastrado.
<ol>
  <li>O sistema verifica a existência do paciente.</li>
  <li>O sistema retorna uma mensagem informando a existência do paciente </li>
</ol>


#### 2.3. Fluxos de Exceção
##### [FE01] O campos são preenchidos de forma incorreta.
<ol>
  <li>O sistema exibe uma mensagem de erro.</li>
</ol>

### 3. Regras de Negócio
#### 3.1. Dados de Preenchimento de Cadastro

| Campo | Formato | Obrigatoriedade | Domínio |
|:-----:|:-------:|:---------------:|:-------:|
| Nome do paciente | String | Sim | - |
| Nome do responsável | String | Sim | - |
| Data de Nascimento | Date | Sim | - |
| Sexo | Char | Sim | - |

### 4. Condições Posteriores
A nova conta de paciente estar cadastrada no sistema.


## 2. UC03 - Classificar o Paciente com Nível de Gravidade
### 1.1 Descrição
Esse caso de uso envolve a classificação de risco com base na seleção de sintomas predefinidos no sistema.

### 1.2 Ator Principal
Atendente.

### 1.3 Condições prévias
O atendente deve estar logado no sistema.
O Paciente deve está cadastrado no sistema.

### 2. Fluxo de Eventos
#### 2.1 Fluxo Básico
<ol>
  <li>O atendente seleciono o paciente que será classificado.</li>
  <li>O sistema sugere os sintomas a ser selecionados.</li>
  <li>O atendente marca “sim” ou “não” para o sintoma sugerido.</li>
  <li>De acordo com os sintomas selecionados, o sistema mostra a porcentagem de gravidade do paciente.</li>
  <li>O usuário seleciona a opção “Classificar Risco” [FA01].</li>
  <li>O sistema classifica a gravidade do paciente em grave ou ambulatorial [FE01].</li>
  <li>Fim do caso de uso.</li>
</ol>

#### 2.2 Fluxos Alternativos
##### [FA01] O usuário reinicia a classificação de risco do paciente.
<ol>
  <li>O usuário seleciona a opção “reiniciar classificação”.</li>
  <li>O sistema recomeça a classificação de risco do paciente.</li>
</ol>

#### 2.3. Fluxos de Exceção
##### [FE01]  O Usurário não insere sintomas para a classificação.
<ol>
  <li>O sistema exibe a mensagem “Não foram marcados sintomas do paciente. Por favor, selecione os sintomas do paciente .”.</li>
</ol>

### 3. Regras de Negócio
#### 3.1.  Requisitos para Seleção de Sintomas
O usuário só poderá selecionar “sim” ou “não” para os sintomas sugeridos pelo sistema.

### 4. Condições Posteriores
O sistema gera um relatório do paciente classificado pelo atendente com o auxílio do sistema, e o armazena no banco de dados.


## 3. UC04 - Visualizar Estatísticas
### 1.1 Descrição
O seguinte caso de uso consiste na organização dos dados registrados pelos usuários, assim como dos dados obtidos a partir destes, na forma de gráficos e tabelas, auxiliando no estudo e planejamento para uma melhora nos atendimentos futuros.

### 1.2 Ator Principal
Administrador.

### 1.3 Condições prévias
O administrador deve estar logado no sistema.

### 2. Fluxo de Eventos
#### 2.1 Fluxo Básico
<ol>
  <li>O usuário acessa a aba “Estatísticas”.</li>
  <li>O usuário seleciona o tipo de dado que ele deseja visualizar[FA01, FA02, FA03].</li>
  <li>O sistema exibe os dados desejados.</li>
  <li>Fim do caso de uso.</li>
</ol>

#### 2.2 Fluxos Alternativos
##### [FA01] O usuário seleciona um gráfico/tabela específico.
<ol>
  <li>O usuário seleciona um dos gráficos/tabelas apresentados.</li>
  <li>O sistema exibe uma página detalhada do gráfico/tabela escolhido.</li>
</ol>

##### [FA02] O usuário filtra a exibição de estatísticas por tipo de dado.
<ol>
  <li>O usuário seleciona um tipo de dado em uma lista.</li>
  <li>O sistema exibe gráficos/tabelas que correspondem ao tipo de dado escolhido.</li>
</ol>

##### [FA03]  O usuário filtra a exibição de estatísticas por um período de tempo personalizado.
<ol>
  <li>O usuário modifica a data de início e a data de término.</li>
  <li>O sistema exibe gráficos/tabelas que correspondem ao intervalo de tempo escolhido.</li>
</ol>

### 3. Regras de Negócio
#### 3.1. Requisitos para Seleção de Sintomas
O administrador pode utilizar filtros pré-determinados na geração de gráficos/tabelas, bem como pode personalizar um intervalo de tempo específico, de acordo com as suas necessidades.

### 4. Condições Posteriores
Não se aplica.


## 3. UC05 - Visualizar Histórico
### 1.1 Descrição
O seguinte caso de uso consiste na organização, na forma de lista, do histórico de atendimentos realizados por um atendente.

### 1.2 Ator Principal
Administrador e Atendente.

### 1.3 Condições prévias
Os atores  devem estar logado no sistema.

### 2. Fluxo de Eventos
#### 2.1 Fluxo Básico
<ol>
  <li>O usuário seleciona a aba “Histórico”.</li>
  <li>O sistema exibe o histórico geral de todos os atendimentos realizados recentemente [FA01, FA02].</li>
  <li>Fim do caso de uso.</li>
</ol>

#### 2.2 Fluxos Alternativos
##### [FA01] O usuário procura o histórico avançando as páginas.
<ol>
  <li>O usuário seleciona entre as opções “Próxima Página” e “Página Anterior”, caso existam.</li>
  <li>O usuário visualiza outros pacientes classificados.</li>
</ol>

##### [FA02] O usuário filtra o histórico por atendentes.
<ol>
  <li>O usuário seleciona a opção “Filtrar Registro”</li>
  <li>O usuário pesquisa o nome do atendente.</li>
  <li>O usuário visualiza os últimos pacientes classificados por aquele atendente.</li>
</ol>

### 4. Condições Posteriores
Não se aplica.