# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  23/08/2017  | 0.1 | Abertura do documento | Victor Alves, Diego Resende |
|  24/08/2017  | 0.2 | Adição dos casos de uso | Victor Alves, Diego Resende |
|  26/08/2017  | 0.3 | Revisão e alteração dos casos de uso | Diego Resende, Martha Dantas, Jhonatan Alves |
|  29/08/2017  | 0.4 | Revisão e modificações simples no documento | Victor Alves |


## 1. UC01 - Manter Administrador
### 1.1 Descrição
Com este caso de uso, ocorre o gerenciamento, isto é, criação, atualização e exclusão das contas de administrador.

### 1.2 Ator Principal
Administrador.

### 1.3 Condições prévias
O usuário deve possuir requisitos mínimos para ser considerado um administrador.

### 2. Fluxo de Eventos 
#### 2.1 Fluxo Básico
<ol>
  <li>O administrador seleciona a opção de cadastro [FA01].</li>
  <li>O sistema exibe a página de cadastro.</li>
  <li>O administrador preenche os campos com os dados: nome de usuário, senha e confirmação de senha [FA02].</li>
  <li>O administrador seleciona a opção “Confirmar”.</li>
  <li>O sistema fará valida os campos preenchidos [FE01, FE02, FE03].</li>
  <li>O sistema exibe a mensagem “Cadastro efetuado com sucesso”.</li>
  <li>O sistema exibe a página de administrador[FA04, FA05].</li>
  <li>Fim do caso de uso.</li>
</ol>

#### 2.2 Fluxos Alternativos
##### [FA01] O administrador já é cadastrado.
<ol>
  <li>O administrador preenche os campos com os dados: nome de usuário e senha.</li>
  <li>O administrador seleciona a opção “Login”.</li>
  <li>O sistema os valida os campos preenchidos [FE01, FE02].</li>
  <li>O sistema verifica se a conta é de administrador.</li>
  <li>O sistema exibe a página de administrador.</li>
  <li>O login é efetuado com sucesso.</li>
</ol>

##### [FA02] O administrador cancela o cadastro.
<ol>
  <li>O administrador seleciona a opção “Cancelar Cadastro”.</li>
  <li>O sistema exibe a página de login.</li>
  <li>O cadastro é cancelado com sucesso.</li>
</ol>

##### [FA03] O administrador altera seus dados cadastrais.
<ol>
  <li>O administrador seleciona a opção “Alterar Dados”.</li>
  <li>O sistema exibe a página de atualização de dados.</li>
  <li>O administrador altera os dados desejados.</li>
  <li>O administrador seleciona a opção “Confirmar”.</li>
  <li>O sistema valida os novos dados [FE01, FE02].</li>
  <li>O sistema exibe a página de administrador.</li>
  <li>Os dados são alterados com sucesso.</li>
</ol>

##### [FA04] O administrador exclui a sua conta.
<ol>
  <li>O administrador seleciona a opção “Excluir Conta”.</li>
  <li>O sistema exibe caixa de mensagem confirmando a exclusão da conta.</li>
  <li>O usuário seleciona a opção “Confirmar” [FA05].</li>
  <li>O sistema exibe a página de login.</li>
  <li>A conta é excluída com sucesso.</li>
</ol>

##### [FA05] O administrador cancela a exclusão da conta.
<ol>
  <li>O administrador seleciona a opção “Cancelar”.</li>
  <li>O sistema exibe a página de administrador.</li>
  <li>A exclusão é cancelada com sucesso.</li>
</ol>

#### 2.3. Fluxos de Exceção
##### [FE01] O nome de usuário está inválido ou nulo.
<ol>
  <li>O sistema exibe a mensagem “Usuário inválido ou nulo.”.</li>
</ol>

##### [FE02] A senha está inválida ou nula.
<ol>
  <li>O sistema exibe a mensagem “Senha inválida ou nula.”.</li>
</ol>

##### [FE03] A confirmação de senha não confere com a senha inserida anteriormente.
<ol>
  <li>O sistema exibe a mensagem “A confirmação de senha não confere.”.</li>
</ol>

### 3. Regras de Usuário
#### 3.1. Dados de Preenchimento de Administrador

| Campo | Formato | Obrigatoriedade | Domínio |
|:-----:|:-------:|:---------------:|:-------:|
| Nome de Usuário | String de no mínimo 8 caracteres | Sim | - |
| Senha | String de no mínimo 8 caracteres | Sim | - |
| Confirme a senha | String de no mínimo 8 caracteres | Sim | - |

### 4. Condições Posteriores
Não se aplica.

## 2. UC02 - Manter Responsável por Triagem
### 1.1 Descrição
Com este caso de uso, ocorre o gerenciamento, isto é, criação, atualização e exclusão das contas de responsável pela triagem.

### 1.2 Ator Principal
Responsável por Triagem (usuário comum).

### 1.3 Condições prévias
O usuário deve possuir requisitos mínimos para ser considerado um responsável pela triagem.

### 2. Fluxo de Eventos 
#### 2.1 Fluxo Básico
<ol>
  <li>O usuário seleciona a opção de cadastro [FA01].</li>
  <li>O sistema exibe a página de cadastro.</li>
  <li>O usuário preenche os campos com os dados: nome de usuário, senha e confirmação de senha [FA02].</li>
  <li>O usuário seleciona a opção “Confirmar”.</li>
  <li>O sistema valida os campos preenchidos [FE01, FE02, FE03].</li>
  <li>O sistema exibe a mensagem “Cadastro efetuado com sucesso”.</li>
  <li>O sistema exibe a página de triagem.</li>
  <li>Fim do caso de uso [FA03, FA04, FA05].</li>
</ol>

#### 2.2 Fluxos Alternativos
##### [FA01] O usuário já é cadastrado.
<ol>
  <li>O usuário preenche os campos com os dados: nome de usuário e senha.</li>
  <li>O usuário seleciona a opção “Login”.</li>
  <li>O sistema valida os campos preenchidos [FE01, FE02].</li>
  <li>O sistema verifica que a conta é de usuário.</li>
  <li>O sistema exibe a página de triagem.</li>
  <li>O login é efetuado com sucesso.</li>
</ol>

##### [FA02] O usuário cancela o cadastro.
<ol>
  <li>O usuário seleciona a opção “Cancelar Cadastro”.</li>
  <li>O sistema exibe a página de login.</li>
  <li>O cadastro é cancelado com sucesso.</li>
</ol>

##### [FA03] O usuário altera seus dados cadastrais.
<ol>
  <li>O usuário seleciona a opção “Alterar Dados”.</li>
  <li>O sistema exibe a página de atualização de dados.</li>
  <li>O usuário altera os dados desejados.</li>
  <li>O usuário seleciona a opção “Confirmar”.</li>
  <li>O sistema valida os novos dados [FE01, FE02].</li>
  <li>O sistema exibe a página de triagem.</li>
  <li>Os dados são alterados com sucesso.</li>
</ol>

##### [FA04] usuário exclui a sua conta.
<ol>
  <li>O usuário seleciona a opção “Excluir Conta”.</li>
  <li>O sistema exibe caixa de mensagem confirmando a exclusão da conta.</li>
  <li>O usuário seleciona a opção “Confirmar” [FA05].</li>
  <li>O sistema exibe a página de login.</li>
  <li>A conta é excluída com sucesso.</li>
</ol>

##### [FA05] O usuário cancela a exclusão da conta.
<ol>
  <li>O usuário seleciona a opção “Cancelar”.</li>
  <li>O sistema exibe a página de administrador.</li>
  <li>A exclusão é cancelada com sucesso.</li>
</ol>

#### 2.3. Fluxos de Exceção
##### [FE01] O nome de usuário está inválido ou nulo.
<ol>
  <li>O sistema exibe a mensagem “Usuário inválido ou nulo.”.</li>
</ol>

##### [FE02] A senha está inválida ou nula.
<ol>
  <li>O sistema exibe a mensagem “Senha inválida ou nula.”.</li>
</ol>

##### [FE03] A confirmação de senha não confere com a senha inserida anteriormente.
<ol>
  <li>O sistema exibe a mensagem “A confirmação de senha não confere.”.</li>
</ol>

### 3. Regras de Usuário
#### 3.1. Dados de Preenchimento de usuário

| Campo | Formato | Obrigatoriedade | Domínio |
|:-----:|:-------:|:---------------:|:-------:|
| Nome de Usuário | String de no mínimo 8 caracteres | Sim | - |
| Senha | String de no mínimo 8 caracteres | Sim | - |
| Confirme a senha | String de no mínimo 8 caracteres | Sim | - |

### 4. Condições Posteriores
Não se aplica.

## 3. UC03 - Classificar o paciente com nível de gravidade
### 1.1 Descrição
Esse caso de uso envolve o registro dos sintomas de pacientes por parte dos responsáveis pela triagem durante o atendimento para a classificação de risco.

### 1.2 Ator Principal
Responsável por Triagem (usuário comum).

### 1.3 Condições prévias
O usuário deve estar logado no sistema

### 2. Fluxo de Eventos 
#### 2.1 Fluxo Básico
<ol>
  <li>O usuário acessa o campo em branco.</li>
  <li>O sistema exibe as opções de sintomas registrados com mais frequência.</li>
  <li>O usuário seleciona a(s) opção(ões) desejadas, de acordo com a análise sintomática do paciente [FA01, FE01].</li>
  <li>O usuário seleciona a opção “Classificar Risco” [FA02, FA03].</li>
  <li>O sistema classifica a gravidade do paciente.</li>
  <li>Fim do caso de uso.</li>
</ol>

#### 2.2 Fluxos Alternativos
##### [FA01] O usuário digita opção(ões) de sintoma(s) não sugerida(s) pelo sistema.
<ol>
  <li>O usuário insere caracteres referentes ao sintoma buscado por ele.</li>
  <li>A medida em que os caracteres são inseridos, o sistema filtra as sugestões, baseando-se em sintomas cujos nomes se iniciam com a mesma sequência de caracteres.</li>
  <li>O usuário seleciona uma das opções sugeridas após a busca.</li>
  <li>O sintoma desejado é adicionado ao prognóstico do paciente.</li>
</ol>

##### [FA02] O usuário retira uma das opções de sintomas selecionadas.
<ol>
  <li>O usuário marca o “X” que se se encontra ao lado do sintoma a ser retirado.</li>
  <li>O sintoma é retirado do prognóstico do paciente.</li>
</ol>

##### [FA03] O usuário retira todas as opções de sintomas selecionadas.
<ol>
  <li>O usuário seleciona a opção “Limpar”.</li>
  <li>O sistema retira todos os sintomas do prognóstico do paciente.</li>
</ol>

#### 2.3. Fluxos de Exceção
##### [FE01] O Usurário não insere sintomas para a classificação.
<ol>
  <li>O sistema exibe a mensagem “Não foram inseridos os sintomas. Por favor, insira os sintomas do paciente .”.</li>
</ol>

### 3. Regras de Usuário
#### 3.1. Requisitos para Seleção de Sintomas
Ao usuário comum só é permitida a seleção de sintomas pré-registrados no sistema. É obrigatório selecionar uma quantidade mínima de sintomas para que a classificação de risco seja feita.

### 4. Condições Posteriores
O sistema cadastra os sintomas e retorna a gravidade do paciente para o usuário.

## 4. UC04 - Permitir ao Usuário a Análise Estatística dos Prognósticos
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
  <li>O sistema exibe gráficos e tabelas de dados variados em um intervalo de tempo padrão[FA01, FA02, FA03].</li>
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

##### [FA03] O usuário filtra a exibição de estatísticas por período de tempo.
<ol>
  <li>O usuário seleciona um período de tempo em uma lista [FA04].</li>
  <li>O sistema exibe gráficos/tabelas que correspondem ao período de tempo escolhido.</li>
</ol>

##### [FA04] O usuário filtra a exibição de estatísticas por um período de tempo personalizado.
<ol>
  <li>O usuário seleciona a opção “Personalizar…” na lista de períodos de tempo.</li>
  <li>O sistema exibe um campo de personalização de data.</li>
  <li>O usuário seleciona uma data de início e uma data de término.</li>
  <li>O sistema exibe gráficos/tabelas que correspondem ao intervalo de tempo escolhido.</li>
</ol>

### 3. Regras de Usuário
#### 3.1. Requisitos para Seleção de Sintomas
O administrador pode utilizar filtros pré-determinados na geração de gráficos/tabelas, bem como pode personalizar um intervalo de tempo específico, de acordo com as suas necessidades.

### 4. Condições Posteriores
Não se aplica.

## 5. UC05 - Histórico de triagem
### 1.1 Descrição
Neste caso de uso, o sistema irá mostrar ao usuário os prognósticos cadastrados durante um período de tempo selecionado.

### 1.2 Ator Principal
Administrador.

### 1.3 Condições prévias
O usuário deve estar logado como administrador na aplicação

### 2. Fluxo de Eventos 
#### 2.1 Fluxo Básico
<ol>
  <li>O administrador seleciona a opção de login.</li>
  <li>O sistema exibe a página principal do administrador.</li>
  <li>O administrador seleciona a opção de histórico.</li>
  <li>O sistema mostrará como padrão o histórico de prognósticos feito no mês[FA01].</li>
  <li>Fim do caso de uso.</li>
</ol>

#### 2.2 Fluxos Alternativos
##### [FA01] O administrador seleciona o período para visualização do histórico.
<ol>
  <li>O administrador seleciona o campo “personalizar período”.</li>
  <li>O administrador insere o período desejado.</li>
  <li>O sistema irá mostrar o histórico dos dados durante o período requerido pelo administrador.</li>
</ol>

### 3. Regras de Usuário
#### 3.1. Requisitos para Seleção de Sintomas
O administrador pode visualizar o histórico dos prognósticos pré-definidos pelo sistema ou estabelecer um período de tempo desejado para a visualização de dados. 

### 4. Condições Posteriores
Não se aplica.















