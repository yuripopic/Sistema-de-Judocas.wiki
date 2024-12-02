# Caso de uso E1 - Adicionar Aluno

## Tabela de Cenário

<table>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.a</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.b</td>
  </tr>
</table>

## Tabela de Decisão

Cenários | 1 | 2 | 3
-- | -- | -- | --
Dados Aluno | Válido | Inválido | Incompleto
Pós-condição | Cadastrado | Erro: Dados inválidos <br> Solicita correção dos dados | Erro: Dados incompletos <br> Solicita preenchimento dos campos obrigatórios

## Roteiro de teste

### Cenário 1 - Cadastro de Aluno com Sucesso
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Cadastrar Aluno".
3. Após o sistema exibir a tela de cadastro de alunos, o usuário deve:
   - Verificar se os campos estão vazios.
   - Preencher os dados do aluno no sistema.
   - Selecionar a opção "Confirmar Cadastro".
4. Verificar se o sistema confirma a filiação do aluno e fornece o número de filiado.

### Cenário 2 - Cadastro com Dados Inválidos
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Cadastrar Aluno".
3. Após o sistema exibir a tela de cadastro de alunos, o usuário deve:
   - Verificar se os campos estão vazios.
   - Preencher os dados do aluno no sistema com dados inválidos.
   - Selecionar a opção "Confirmar Cadastro".
4. Verificar se o sistema exibe o aviso sobre os dados inválidos.
5. Verificar se o sistema retorna para a tela de "Cadastrar Aluno" para que o usuário possa corrigir os dados.



### Cenário 3 - Cadastro com Dados Incompletos
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Cadastrar Aluno".
3. Após o sistema exibir a tela de cadastro de alunos, o usuário deve:
   - Verificar se os campos estão vazios.
   - Preencher os dados do aluno no sistema com dados incompletos (dados obrigatórios não fornecidos).
   - Selecionar a opção "Confirmar Cadastro".
4. Verificar se o sistema exibe o aviso sobre os dados obrigatórios não fornecidos.
5. Verificar se o sistema retorna para a tela de "Cadastrar Aluno" para que o usuário forneça os dados obrigatórios.

***

# Caso de uso E2 – Atualizar Aluno 

### Tabela de Cenário

<table>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 3.a</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.a</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.b</td>
  </tr>
</table>


### Tabela de Decisão


Cenário | 1 | 2 | 3 | 4
-- | -- | -- | -- | --
Nº de Registro do Aluno | Informado | Não informado | Informado | Informado
Dados do Aluno | Válidos | Válidos | Inválidos | Incompleto
Pós-condição | Atualização confirmada. | O sistema retorna uma lista de possíveis alunos | Erro: Dados inválidos. Solicita correção dos dados | Erro: Dados incompletos. Solicita fornecimento dos dados

### Roteiro de teste

### Cenário 1 - Atualização de Dados do Aluno com Sucesso
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Aluno".
3. Após o sistema exibir a tela de atualização de alunos, o usuário deve:
   - Fornecer o número de registro do aluno a ser atualizado.
   - Verificar se o sistema exibe os dados atuais do aluno.
   - Preencher os novos dados do aluno no sistema.
   - Selecionar a opção "Atualizar Dados".
4. Verificar se o sistema confirma a atualização dos dados do aluno.


### Cenário 2 - Atualização de Dados com Número de Registro Desconhecido
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Aluno".
3. Após o sistema exibir a tela de atualização de alunos, o usuário deve:
   - Selecionar a opção "Procurar Aluno".
4. Verificar se o sistema exibe a tela de busca de alunos.
5. Fornecer ao sistema os dados conhecidos sobre o aluno.
6. Selecionar a opção "Buscar".
7. Verificar se o sistema retorna uma lista de possíveis alunos.
8. Selecionar o aluno desejado.
9. Verificar se os dados do aluno selecionado são exibidos corretamente.
10. Preencher os novos dados do aluno no sistema.
11. Selecionar a opção "Atualizar Dados".
12. Verificar se o sistema confirma a atualização dos dados do aluno.


### Cenário 3 - Atualização com Dados Inválidos
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Aluno".
3. Após o sistema exibir a tela de atualização de alunos, o usuário deve:
   - Fornecer o número de registro do aluno a ser atualizado.
4. Verificar se o sistema exibe os dados atuais do aluno.
5. Preencher os novos dados do aluno no sistema com dados inválidos.
6. Selecionar a opção "Atualizar Dados".
7. Verificar se o sistema exibe o aviso sobre dados inválidos.
8. Verificar se o sistema retorna para a tela de "Atualizar Aluno" para que o usuário possa corrigir os dados.


### Cenário 4 - Atualização com Dados Incompletos
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Aluno".
3. Após o sistema exibir a tela de atualização de alunos, o usuário deve:
   - Fornecer o número de registro do aluno a ser atualizado.
4. Verificar se o sistema exibe os dados atuais do aluno.
5. Preencher os novos dados do aluno no sistema com dados incompletos (dados obrigatórios não fornecidos).
6. Selecionar a opção "Atualizar Dados".
7. Verificar se o sistema exibe o aviso sobre dados obrigatórios não fornecidos.
8. Verificar se o sistema retorna para a tela de "Atualizar Aluno" para que o usuário forneça os dados obrigatórios.

***

# Caso de uso E4 - Buscar Aluno 

### Tabela de Cenário

<table>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
<tr>
    <td>1</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.a</td>
  </tr>
</table>

### Tabela de Decisão


Cenários | 1 | 2
-- | -- | --
Dados Aluno | Encontrado | Não encontrado
Pós-condição | Exibe dados | Erro: Nenhum aluno foi encontrado

### Roteiro de teste


***


# Caso de uso E5 – Adicionar Professor 

### Tabela de Cenário



### Tabela de Decisão



### Roteiro de teste


***


# Caso de uso E6 – Atualizar Professor

### Tabela de Cenário



### Tabela de Decisão



### Roteiro de teste


***


# Caso de uso E8 – Buscar Professor

### Tabela de Cenário



### Tabela de Decisão



### Roteiro de teste


***


# Caso de uso E9 – Adicionar Entidade

### Tabela de Cenário



### Tabela de Decisão



### Roteiro de teste


***


# Caso de uso E10 – Atualizar Entidade

### Tabela de Cenário



### Tabela de Decisão



### Roteiro de teste


***


# Caso de uso E12 – Buscar Entidade

### Tabela de Cenário



### Tabela de Decisão



### Roteiro de teste