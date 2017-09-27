# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
| 07/09/2017 | 0.1 | Criação do documento | Bruno Dantas, Paulo Vitor, Victor Alves |
| 07/09/2017 | 0.2 | Adição dos TC-UC01 e TC-UC02 | Bruno Dantas, Paulo Vitor, Victor Alves |
| 08/09/2017 | 0.3 | Adição dos TC-UC03, TC-UC04 e TC-UC05 | Bruno Dantas, Paulo Vitor, Victor Alves |
| 09/09/2017 | 0.4 | Revisão do documento | Victor Alves |


# Sumário

[1. TC-UC01 - Manter Usuário](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Teste/_edit#tc-uc01---manter-usu%C3%A1rio)

[2. TC-UC02 - Manter Paciente](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Teste/_edit#tc-uc02---manter-paciente)

[3. TC-UC03 - Classificar o Paciente com Nível de Gravidade](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Teste/_edit#tc-uc03---classificar-paciente-com-n%C3%ADvel-de-gravidade)

[4. TC-UC04 - Visualizar Estatísticas de Prognósticos](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Teste/_edit#tc-uc04---visualizar-estat%C3%ADsticas-de-progn%C3%B3sticos)

[5. TC-UC05 - Visualizar o Histórico de Prognósticos](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Teste/_edit#tc-uc05---visualizar-o-hist%C3%B3rico-de-progn%C3%B3stico)


## TC-UC01 - Manter Usuário

### Suíte de Teste de Cadastro

### TC01 - Botão “Registrar-se”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Registrar-se” está direcionando corretamente para a página de cadastro de usuário (atendente e recepcionista).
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

### TC08 - Campo “Endereço” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Endereço” foi preenchido.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong> Não se aplica.
</li>
</ul>
 
### TC09 - Campo “Endereço” Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Endereço” foi preenchido corretamente pelo usuário.</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Campo “Endereço” não ultrapassar limite mínimo de caracteres.
</li>
</ul>
 
### TC10 - Campo “Responsável” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Responsável” foi preenchido.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
### TC11 - Campo “Responsável” Inválido
<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Responsável” foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.</li>
<li><strong> Pós-condições: </strong> O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Campo “Responsável” não ultrapassar limite mínimo de caracteres.
</li>
</ul>
 
### TC12 - Campo “Filiação” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Filiação” foi preenchido.
</li>
<li><strong> Pré-condições: </strong> O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
### TC13 - Campo “Filiação” Inválido

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o campo “Filiação” foi preenchido corretamente pelo usuário.
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar Paciente”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não foi preenchido corretamente.
</li>
<li><strong> Dados necessários:</strong>Campo “Filiação” não ultrapassar limite mínimo de caracteres.
</li>
</ul>
 
### TC14 - Botão “Cadastrar” 
<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão ‘Cadastrar’ está salvando e indo para página de classificação (atendente).
</li>
<li><strong> Pré-condições: </strong>O usuário se encontra na página de cadastro de paciente e clica no botão “Cadastrar”.
</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o cadastro do paciente foi concluído com sucesso. O usuário se encontra na página de classificação (atendente).
</li>
<li><strong> Dados necessários:</strong>Todos os campos do cadastro terem sido preenchidos corretamente.</li>
</ul>
 
## Suíte de Teste de Alteração dos Dados do Paciente

### TC01 - Link “Editar Pacientes”

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o link “Editar Pacientes” direciona o usuário à página com a lista de pacientes para alteração de dados.</li>
<li><strong> Pré-condições: </strong> O usuário está logado, se encontra na página inicial e clica no link “Editar Pacientes”.
</li>
<li><strong> Pós-condições: </strong>O sistema direciona o usuário para a página com a lista de pacientes para alteração de dados.
</li>
<li><strong> Dados necessários:</strong> E-mail e senha válidos registrados no sistema.
</li>
</ul>
 
### TC02 - Botão “Editar”

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o botão “Editar” direciona o usuário para a página de alteração de dados de um paciente específico.
</li>
<li><strong> Pré-condições: </strong>O usuário está logado, se encontra na página inicial, clica no link “Editar Pacientes”, seleciona um paciente da lista e clica no botão “Editar”.
</li>
<li><strong> Pós-condições: </strong>O sistema direciona o usuário para a página de alteração de dados de um paciente específico.
</li>
<li><strong> Dados necessários:</strong>E-mail e senha válidos registrados no sistema.
</li>
</ul>
 
### TC03 - Botão “Alterar Paciente”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Alterar Paciente” exibe opções para confirmar a alteração.
</li>
<li><strong> Pré-condições: </strong>O usuário está logado, se encontra na página de alteração de dados do paciente e clica no botão “Alterar Paciente”.
</li>
<li><strong> Pós-condições: </strong>O sistema exibe as opções para confirmar a alteração.
</li>
<li><strong> Dados necessários:</strong>Novos dados válidos inseridos.
</li>
</ul>
 
### TC04 - Botão “Sim, altere o paciente”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Sim, altere o paciente” altera os dados do paciente.
</li>
<li><strong> Pré-condições: </strong>O usuário está logado, se encontra na página de alteração de dados do paciente, clica no botão “Alterar Paciente” e então no botão “Sim, altere o paciente”.
</li>
<li><strong> Pós-condições: </strong>O sistema direciona o usuário para a página inicial.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
### TC05 - Botão “Cancelar”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Cancelar” retorna o usuário para a página de alteração de dados do paciente.
</li>
<li><strong> Pré-condições: </strong> O usuário está logado, se encontra na página de alteração de dados do paciente, clica no botão “Alterar” e então no botão “Cancelar”.</li>
<li><strong> Pós-condições: </strong>O sistema mantém o usuário na página de alteração do dados do paciente, e os dados não são alterados.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
## Suíte de Teste de Exclusão dos Dados

### TC01 - Botão “Excluir Conta do Paciente”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Excluir Paciente” apaga o paciente do sistema.
</li>
<li><strong> Pré-condições: </strong> Estar logado como Administrador, e estar na página de alteração de dados do paciente, selecionar o paciente desejado e clica no botão “Excluir Paciente”.
</li>
<li><strong> Pós-condições: </strong>O sistema direciona o paciente uma tela de confirmação de exclusão de conta do paciente.
</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
### TC02 - Botão “Sim, exclua o paciente”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Sim, exclua o paciente” apaga o paciente do sistema.</li>
<li><strong> Pré-condições: </strong>Estar logado como Administrador, estar na página de alteração de dados do paciente, clica no botão “Excluir Paciente” e clica no botão “Sim, exclua o paciente”.</li>
<li><strong> Pós-condições: </strong>O sistema exclui a conta do paciente desejado, e volta para a página de alteração de conta do paciente.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>

### TC03 - Botão “Cancelar”

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o botão “Cancelar” retorna o Administrador para a página de alteração de dados do paciente.</li>
<li><strong> Pré-condições: </strong>Estar logado como Administrador, estar na página de alteração de dados do paciente, clica no botão “Excluir Paciente” e clica no botão “Cancelar”.</li>
<li><strong> Pós-condições: </strong>O sistema retorna o Administrador para a página de alteração de dados do paciente.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
## TC-UC03 - Classificar Paciente com Nível de Gravidade

## Suíte de Teste de Classificação de Paciente

### TC01 - Botão “Começar Classificação”

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o botão “Começar Classificação” está direcionando corretamente para a página de Classificar de paciente.</li>
<li><strong> Pré-condições: </strong> O atendente deve estar logado, estar na página inicial, e clica no botão “Começar Classificação”.</li>
<li><strong> Pós-condições: </strong> O sistema direciona usuário para a  página de Classificar paciente.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
### TC02 - Caixa de seleção “Idade” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a caixa de seleção “Idade”  foi preenchido.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
### TC03 - Caixa de seleção “Prostrado” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a caixa de seleção “Prostrado”  foi preenchido.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong> Não se aplica.</li>
</ul>
 
### TC04 - Caixa de seleção “Má respiração” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a caixa de seleção “Má respiração”  foi preenchido.</li>
<li><strong> Pré-condições: </strong> O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
### TC05 - Caixa de seleção “Febre” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a caixa de seleção “Febre”  foi preenchido.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
### TC06 - Caixa de seleção “Irritado” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a caixa de seleção “Irritado”  foi preenchido.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong> Não se aplica.</li>
</ul>
 
### TC07 - Caixa de seleção “Inconsciente” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a caixa de seleção “Inconsciente”  foi preenchido.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
### TC08 - Caixa de seleção “Pálido” Nulo

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se a caixa de seleção “Pálido”  foi preenchido.</li>
<li><strong> Pré-condições: </strong> O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
### TC09 - Caixa de seleção “Disúria” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a caixa de seleção “Disúria”  foi preenchido.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
 
### TC10 - Caixa de seleção “Convulsão” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a caixa de seleção “Convulsão”  foi preenchido.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong> Não se aplica.
</li>
</ul>
 
### TC11 - Caixa de seleção “Dor de Cabeça” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a caixa de seleção “Dor de Cabeça”  foi preenchido.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
### TC12 - Caixa de seleção “Brincando” Nulo

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a caixa de seleção “Brincando”  foi preenchido.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clicar no botão “Classificar Risco”.</li>
<li><strong> Pós-condições: </strong>O sistema apresenta uma mensagem de que o campo não pode ser nulo.</li>
<li><strong> Dados necessários:</strong> Não se aplica.
</li>
</ul>
 
### TC13 - Botão “Reiniciar Classificação”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Reiniciar Classificação” recomeça a classificação dos sintomas.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clica no botão “Reiniciar Classificação”.</li>
<li><strong> Pós-condições: </strong>O sistema direciona usuário para o início da página de Classificação de sintomas.</li>
<li><strong> Dados necessários:</strong>Ter começado uma Classificação.</li>
</ul>
 
### TC14 - Botão “Cancelar Classificação”
<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o botão “Cancelar Classificação” está cancelando a classificação, e direcionando corretamente para a página inicial do atendente.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, e clica no botão “Cancelar Classificação”.</li>
<li><strong> Pós-condições: </strong>O sistema direciona usuário para a  página inicial do atendente.</li>
<li><strong> Dados necessários:</strong>Ter começado uma Classificação.</li>
</ul>
 
### TC15 - Botão “Classificar Risco” 

<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o botão “Classificar Risco” redireciona o usuário para  a página de resultado da classificação.</li>
<li><strong> Pré-condições: </strong>O atendente deve estar logado, estar na página de classificação de sintomas, ter respondido todos os casos corretamente,  e clicar no botão “Classificar Risco”.
</li>
<li><strong> Pós-condições: </strong>O sistema direciona usuário para a página de resultado da classificação.</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>

## TC-UC04 - Visualizar Estatísticas de Prognósticos

## Suíte de Teste de Estatísticas
 
### TC01 - Aba “Estatísticas” 

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a aba “Estatísticas” direciona o usuário à página de estatísticas.</li>
<li><strong> Pré-condições: </strong>O administrador está logado, se encontra na página inicial, e clica na aba “Estatísticas”</li>
<li><strong> Pós-condições: </strong>O administrador se encontra na página de estatísticas.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
 
### TC02 - Seleção de Tipo de Dado 

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se a lista de tipos de dados responde corretamente à seleção de um dos tipos, modificando a página de estatísticas conforme tal seleção.</li>
<li><strong> Pré-condições: </strong>O administrador está logado, se encontra na página de estatísticas, clica na caixa de seleção de tipo de dado e seleciona um dos tipos.</li>
<li><strong> Pós-condições: </strong>A página exibe estatísticas baseado no tipo selecionado.</li>
<li><strong> Dados necessários:</strong>Tipo de dado selecionado.
</li>
</ul>
  
### TC03 - Seleção Específica de Gráfico/Tabela 

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o clique em um gráfico/tabela específico direciona o usuário à página de detalhes deste dado.</li>
<li><strong> Pré-condições: </strong>O administrador está logado, se encontra na página de estatísticas, clica na caixa de seleção de tipo de dado, seleciona um dos tipos e seleciona um dos gráficos/tabelas.</li>
<li><strong> Pós-condições: </strong>O administrador se encontra na página de detalhes sobre o gráfico/tabela escolhido.</li>
<li><strong> Dados necessários:</strong>Tipo de dado e gráfico/tabela selecionados.</li>
</ul>

### TC04 - Filtro por Período de Tempo 

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se as caixas de data de início e data de término respondem corretamente ao preenchimento, modificando a página de estatísticas conforme os valores de datas preenchidos.</li>
<li><strong> Pré-condições: </strong>O administrador está logado, se encontra na página de estatísticas, clica na caixa de seleção de tipo de dado, seleciona um dos tipos e preenche as caixas de data de início e data de término.</li>
<li><strong> Pós-condições: </strong>A página exibe estatísticas baseado no intervalo de tempo escolhido.</li>
<li><strong> Dados necessários:</strong>Tipo de dado e data de início e término desejados.</li>
</ul>
  
## TC-UC05 - Visualizar o Histórico de Prognóstico

## Suíte de Teste de Visualização do Histórico
  
### TC01 - Botão “Histórico”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Histórico” está direcionando corretamente para a página de Histórico Geral.</li>
<li><strong> Pré-condições: </strong>O usuário deve estar logado como administrador, estar na página inicial, e clica no botão “Histórico”.</li>
<li><strong> Pós-condições: </strong>O usuário se encontra na página de Histórico Geral.</li>
<li><strong> Dados necessários:</strong>Não se aplica.
</li>
</ul>
  
### TC02 - Botão “Próxima página”/”Página Anterior”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Próxima página” está direcionando corretamente para a próxima página do Histórico Geral.</li>
<li><strong> Pré-condições: </strong>O usuário deve estar logado como administrador, estar na página de Histórico Geral, e clica no botão “Próxima Página”.</li>
<li><strong> Pós-condições: </strong>O usuário se encontra na próxima página do Histórico geral.</li>
<li><strong> Dados necessários:</strong>Ter mais de 20 pacientes classificados.</li>
</ul>
  
### TC03 - Botão “Filtrar Registro”

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o botão “Filtrar Registro” está direcionando corretamente para as opções de filtro para o histórico.</li>
<li><strong> Pré-condições: </strong>O usuário deve estar logado como administrador, estar na página de Histórico Geral, e clica no botão “Filtrar Registro”.</li>
<li><strong> Pós-condições: </strong>O usuário se encontra nas opções de filtro do histórico.</li>
<li><strong> Dados necessários:</strong>Não se aplica.</li>
</ul>
  
### TC04 - Botão “Filtrar”


<ul>
<li><strong> Descrição: </strong> Esse caso de teste verifica se o botão “Filtrar” está direcionando corretamente para o histórico filtrado.</li>
<li><strong> Pré-condições: </strong>O usuário deve estar logado como administrador, estar na página de Filtrar Registro, seleciona o atendente desejado e clica no botão “Filtrar”.</li>
<li><strong> Pós-condições: </strong> O usuário se encontra na página de histórico filtrado.</li>
<li><strong> Dados necessários:</strong>Não se aplica.Ter algum atendente cadastrado.

### TC05 - Selecionar o histórico desejado

<ul>
<li><strong> Descrição: </strong>Esse caso de teste verifica se o selecionar um histórico está direcionando corretamente para os detalhes daquela classificação.</li>
<li><strong> Pré-condições: </strong>O usuário deve estar logado como administrador, estar na página de Histórico, Filtrado ou Geral, e clica em algum histórica.
</li>
<li><strong> Pós-condições: </strong>OO usuário se encontra na página de detalhes do histórico.
</li>
<li><strong> Dados necessários:</strong>Ter algum paciente classificado.
</li>
</ul>