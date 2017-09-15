# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
| 07/09/2017 | 0.1 | Criação do documento | Bruno Dantas, Paulo Vitor, Victor Alves |
| 07/09/2017 | 0.2 | Adição dos TC-UC01 e TC-UC02 | Bruno Dantas, Paulo Vitor, Victor Alves |
| 08/09/2017 | 0.3 | Adição dos TC-UC03, TC-UC04 e TC-UC05 | Bruno Dantas, Paulo Vitor, Victor Alves |
| 09/09/2017 | 0.4 | Revisão do documento | Victor Alves |

## TC-UC01 - Manter Usuário

### Suíte de Teste de Cadastro

### TC01 - Botão “Registrar-se”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Registrar-se” está direcionando corretamente para a página de cadastro de usuário (atendente e funcionário).
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página inicial.</li>
<li><strong> Pós-condições: </strong>O usuário se encontra na página de cadastro.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
### TC02 - Campo “E-mail” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “E-mail” foi preenchido.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
### TC03 - Campo 'E-mail' Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo 'E-mail' foi preenchido corretamente pelo usuário.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro, preencheu o campo “E-mail” incorretamente e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
### TC04 - Campo “Senha” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Senha” foi preenchido.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
### TC05 - Campo 'Senha' Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Senha”' foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
### TC06 - Campo “Confirmação de Senha” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Confirmação de Senha” foi preenchido.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong>O  campo “Senha” ter sido previamente preenchido</li>
</ul>
 
### TC07 - Campo “Confirmação de Senha” Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Confirmação de Senha” foi preenchido corretamente pelo usuário.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>O  campo “Senha” ter sido previamente preenchido </li>
</ul>
 
### TC08 - Campo “Nome” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Nome” foi preenchido pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Não se aplica .
</li>
</ul>
 
### TC09 - Campo “Nome” Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Nome” foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Campo “Nome” não pode ser preenchido com caracteres especiais e não pode ultrapassar o limite mínimo.
</li>
</ul>
 
### TC10 - Campo “Idade” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Idade” foi preenchido pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Não se aplica .
</li>
</ul>
 
### TC11 - Campo “Idade” Inválido

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o campo “Idade” foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong> O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Campo “Idade” não ter sido preenchido por um número inteiro.
</li>
</ul>
 
### TC12 - Campo “CPF” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “CPF” foi preenchido.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong> Não se aplica</li>
</ul>
 
### TC13 - Campo “CPF” Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “CPF” foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Campo “Idade” não ter sido preenchido por um número inteiro.</li>
</ul>
 
### TC14 - Campo “Endereço” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Endereço” foi preenchido.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
### TC15 - Campo “Endereço” Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Endereço” foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong> O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
### TC16 - Botão “Cadastrar” 

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o botão ‘Cadastrar’ está salvando e indo para página de login.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o cadastro foi concluído com sucesso. O usuário se encontra na página de login.
</li>
<li><strong> Dados necessários:</strong>Todos os campos do cadastro terem sido preenchidos corretamente.
</li>
</ul>
 
## Suíte de Teste do Login

### TC01 - Campo “E-mail” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “E-mail” foi preenchido.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de login e clica no botão “Entrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong>Ter um e-mail válido registrado no sistema.
</li>
</ul>

### TC02 - Campo 'E-mail' Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo 'E-mail' foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de login, preencheu o campo “E-mail” incorretamente e clica no botão “Entrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.</li>
<li><strong> Dados necessários:</strong>Ter um e-mail válido registrado no sistema.</li>
</ul>

### TC03 - Campo “Senha” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Senha” foi preenchido.
</li>
<li><strong> Pré-condições: </strong> O usuário se encontra na página de login e clica no botão “Entrar”</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong>Ter uma senha válida registrada no sistema.</li>
</ul>

### TC04 - Campo 'Senha' Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Senha” foi preenchido corretamente pelo usuário.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de login e clica no botão “Entrar”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Ter uma senha válida registrada no sistema. </li>
</ul>

### TC05 - Botão “Entrar” Válido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Entrar” fez a autenticação corretamente.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de login e clica no botão “Entrar”</li>
<li><strong> Pós-condições: </strong>O sistema direciona o usuário para a página inicial.
</li>
<li><strong> Dados necessários:</strong> E-mail e senha inseridos corretamente.
</li>
</ul>

### TC06 - Link “Não tenho uma conta” 

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o link “Não tenho uma conta” direciona o usuário à página de cadastro.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de login e clica no link “Não tenho uma conta”.
</li>
<li><strong> Pós-condições: </strong>O sistema direciona o usuário para a página de cadastro.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>

## Suíte de Teste de Alteração dos Dados

### TC01 - Link “Editar Perfil”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o link “Editar Perfil” direciona o usuário à página de alteração de dados.</li>
<li><strong> Pré-condições: </strong>O usuário está logado, se encontra na página inicial e clica no link “Editar Perfil”.
</li>
<li><strong> Pós-condições: </strong>O sistema direciona o usuário para a página de alteração de dados.</li>
<li><strong> Dados necessários:</strong>E-mail e senha válidos registrados no sistema.</li>
</ul>

### TC02 - Botão “Alterar”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Alterar” exibe opções para confirmar a alteração.
</li>
<li><strong> Pré-condições: </strong>O usuário está logado, se encontra na página de alteração de dados e clica no botão “Alterar”</li>
<li><strong> Pós-condições: </strong>O sistema exibe as opções para confirmar a alteração.
</li>
<li><strong> Dados necessários:</strong>Novos dados válidos inseridos.
</li>
</ul>

### TC03 - Botão “Sim, altere a conta”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Confirmar Alteração” altera os dados do usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário está logado, se encontra na página de alteração de dados, clica no botão “Alterar” e clica no botão “Confirmar Alteração”.
</li>
<li><strong> Pós-condições: </strong>O sistema direciona o usuário para a página inicial.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>

### TC04 - Botão “Cancelar”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Cancelar” retorna o usuário para a página de alteração.
</li>
<li><strong> Pré-condições: </strong> O usuário está logado, se encontra na página de alteração de dados, clica no botão “Alterar” e clica no botão “Cancelar”.</li>
<li><strong> Pós-condições: </strong>O sistema mantém o usuário na página de alteração, e seus dados não são alterados.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>

## Suíte de Teste de Exclusão dos Dados

### TC01 - Botão “Excluir Conta”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Excluir Conta” apaga o usuário do sistema.
</li>
<li><strong> Pré-condições: </strong> Estar logado como Administrador, e estar na página de alteração de dados, selecionar o usuário desejado e clica no botão “Excluir Conta”.
</li>
<li><strong> Pós-condições: </strong>O sistema direciona o usuário uma tela de confirmação de exclusão de conta.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>

### TC02 - Botão “Sim, exclua a conta”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Sim, exclua a conta” apaga o usuário do sistema.
</li>
<li><strong> Pré-condições: </strong>Estar logado como Administrador, estar na página de alteração de dados, clica no botão “Excluir Conta” e clica no botão “Sim, exclua a conta”.
</li>
<li><strong> Pós-condições: </strong>O sistema exclui a conta do usuário desejado, e volta para a página de alteração de conta
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>

### TC03 - Botão “Cancelar”

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o botão “Cancelar” retorna o Administrador para a página de alteração.
</li>
<li><strong> Pré-condições: </strong>Estar logado como Administrador, estar na página de alteração de dados, clica no botão “Excluir Conta” e clica no botão “Cancelar”.
</li>
<li><strong> Pós-condições: </strong>O sistema retorna o Administrador para a página de alteração de dados.</li>
<li><strong> Dados necessários:</strong> Não se aplica.
</li>
</ul>

## TC-UC02 - Manter Paciente

## Suíte de Teste de Cadastro

### TC01 - Botão “Cadastrar Novo Paciente”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Cadastrar Novo Paciente” está direcionando corretamente para a página de cadastro de paciente.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página inicial.</li>
<li><strong> Pós-condições: </strong>O usuário se encontra na página de cadastro de paciente.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>

### TC02 - Campo “Nome” Nulo

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o campo “Nome” foi preenchido pelo usuário.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>

### TC03 - Campo “Nome” Inválido

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o campo “Nome” foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong> O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Campo “Nome” ser preenchido com caracteres especiais ou não ultrapassar o limite mínimo.
</li>
</ul>

### TC04 - Campo “Idade” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Idade” foi preenchido pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>

### TC05 - Campo “Idade” Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Idade” foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Campo “Idade” não ter sido preenchido por um número inteiro.</li>
</ul>

### TC06 - Campo “CPF” Nulo

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o campo “CPF” foi preenchido.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong> Não se aplica.
</li>
</ul>

### TC07 - Campo “CPF” Inválido

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o campo “CPF” foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Campo “CPF” não ter sido preenchido por um número inteiro.
</li>
</ul>

### TC10 - Campo “Idade” Nulo

<ul>
<li><strong> Descrição: </strong></li>
<li><strong> Pré-condições: </strong></li>
<li><strong> Pós-condições: </strong></li>
<li><strong> Dados necessários:</strong></li>
</ul>
 