# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  23/08/2017  | 1.0 | Abertura do documento | Victor Alves, Diego Resende |
|  24/08/2017  | 1.1 | Adição dos casos de uso |Victor Alves, Diego Resende|

## 1. UC01 - Manter Administrador
### 1.1 Descrição
Com este caso de uso, ocorre o gerenciamento, isto é, criação, atualização e exclusão das contas de administrador.

### 1.2 Ator Principal
Administrador.

### 1.3 Condições prévias
O usuário deve possuir requisitos mínimos para ser considerado um administrador.

### 2. Fluxo de Eventos 
### 2.1 Fluxo Básico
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

### 2.2 Fluxos Alternativos
#### [FA01] O administrador já é cadastrado.
<ol>
  <li>O administrador preenche os campos com os dados: nome de usuário e senha.</li>
  <li>O administrador seleciona a opção “Login”.</li>
  <li>O sistema os valida os campos preenchidos [FE01, FE02].</li>
  <li>O sistema verifica se a conta é de administrador.</li>
  <li>O sistema exibe a página de administrador.</li>
  <li>O login é efetuado com sucesso.</li>
</ol>

#### [FA02] O administrador cancela o cadastro.
<ol>
  <li>O administrador seleciona a opção “Cancelar Cadastro”.</li>
  <li>O sistema exibe a página de login.</li>
  <li>O cadastro é cancelado com sucesso.</li>
</ol>

#### [FA03] O administrador altera seus dados cadastrais.
<ol>
  <li>O administrador seleciona a opção “Alterar Dados”.</li>
  <li>O sistema exibe a página de atualização de dados.</li>
  <li>O administrador altera os dados desejados.</li>
  <li>O administrador seleciona a opção “Confirmar”.</li>
  <li>O sistema valida os novos dados [FE01, FE02].</li>
  <li>O sistema exibe a página de administrador.</li>
  <li>Os dados são alterados com sucesso.</li>
</ol>

#### [FA04] O administrador exclui a sua conta.
<ol>
  <li>O administrador seleciona a opção “Excluir Conta”.</li>
  <li>O sistema exibe caixa de mensagem confirmando a exclusão da conta.</li>
  <li>O usuário seleciona a opção “Confirmar” [FA05].</li>
  <li>O sistema exibe a página de login.</li>
  <li>A conta é excluída com sucesso.</li>
</ol>

#### [FA05] O administrador cancela a exclusão da conta.
<ol>
  <li>O administrador seleciona a opção “Cancelar”.</li>
  <li>O sistema exibe a página de administrador.</li>
  <li>A exclusão é cancelada com sucesso.</li>
</ol>

### 2.3. Fluxos de Exceção
#### [FE01] O nome de usuário está inválido ou nulo.
<ol>
  <li>O sistema exibe a mensagem “Usuário inválido ou nulo.”.</li>
</ol>

#### [FE02] A senha está inválida ou nula.
<ol>
  <li>O sistema exibe a mensagem “Senha inválida ou nula.”.</li>
</ol>

#### [FE03] A confirmação de senha não confere com a senha inserida anteriormente.
<ol>
  <li>O sistema exibe a mensagem “A confirmação de senha não confere.”.</li>
</ol>

### 3. Regras de Usuário
#### 3.1. Dados de Preenchimento de Administrador

| Campo | Formato | Obrigatoriedade | Domínio |
|*-----*|*-------*|*---------------*|*-------*|
| Nome de Usuário | String de no mínimo 8 caracteres | Sim | - |
| Senha | String de no mínimo 8 caracteres | Sim | - |
| Confirme a senha | String de no mínimo 8 caracteres | Sim | - |












