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
Pós-condição | Cadastrado | Erro: Dados inválidos <br> Solicita correção | Erro: Dados incompletos <br> Solicita preenchimento dos campos obrigatórios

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
   - Preencher os dados do aluno no sistema com dados incompletos.
   - Selecionar a opção "Confirmar Cadastro".
4. Verificar se o sistema exibe o aviso sobre os dados obrigatórios não fornecidos.
5. Verificar se o sistema retorna para a tela de "Cadastrar Aluno" para que o usuário forneça os dados obrigatórios.

***

# Caso de uso E2 – Atualizar Aluno 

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


## Tabela de Decisão


Cenário | 1 | 2 | 3 | 4
-- | -- | -- | -- | --
Número de Registro informado | Sim | Não | Sim | Sim 
Dados Aluno | Válido | Válido | Inválido | Incompleto
Pós-condição | Atualização confirmada | O sistema retorna resultados obtidos | Erro: Dados inválidos <br> Solicita correção | Erro: Dados incompletos <br> Solicita preenchimento dos campos obrigatórios

## Roteiro de teste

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
    <td>Fluxo alternativo 4.a</td>
  </tr>
</table>

## Tabela de Decisão

Cenários | 1 | 2
-- | -- | --
Dados Aluno | Encontrado | Não encontrado
Pós-condição | Exibe dados encontrados | Erro: Nenhum aluno foi encontrado

## Roteiro de teste

### Cenário 1 - Busca de Aluno com Sucesso
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Pesquisar Aluno".
3. Após o sistema exibir a tela de busca de alunos, o usuário deve:
   - Fornecer ao sistema os dados que ele já sabe sobre o aluno.
4. Selecionar a opção "Buscar".
5. Verificar se o sistema retorna uma lista de possíveis alunos que correspondem aos dados fornecidos.


### Cenário 2 - Busca de Aluno sem Correspondências
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Pesquisar Aluno".
3. Após o sistema exibir a tela de busca de alunos, o usuário deve:
   - Fornecer ao sistema dados que não correspondem a nenhum aluno cadastrado.
4. Selecionar a opção "Buscar".
5. Verificar se o sistema exibe a mensagem informando que nenhum aluno foi encontrado com os dados fornecidos.
6. Verificar se o sistema retorna para a tela de busca para tentar nova busca.


***


# Caso de uso E5 – Adicionar Professor 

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
    <td>Fluxo alternativo 4.4.a</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 7.a</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 7.b</td>
  </tr>
</table>

## Tabela de Decisão

Cenário | 1 | 2 | 3 | 4
-- | -- | -- | -- | --
Professor registrado | Sim | Sim | Não | Não
Dados Professor | Válido | Inválido | Inválido | Incompleto
Pós-condição | Cadastro confirmado <br> Retorna número da carteira de afiliado | Informa que nenhum professor foi encontrado | Erro: Dados inválidos <br> Solicita correção | Erro: Dados incompletos <br> Solicita preenchimento dos campos obrigatórios


## Roteiro de teste

### Cenário 1 - Cadastro de Professor com Sucesso
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Cadastrar Professor".
3. Após o sistema exibir a tela de cadastro de professores, o usuário deve:
   - Se o Professor já for registrado como aluno, o secretário deve:
     1. Selecionar a opção "Buscar Filiado".
     2. Fornecer os dados conhecidos sobre o professor.
     3. Selecionar a opção "Buscar".
     4. Verificar se o sistema exibe uma lista de possíveis professores.
     5. Selecionar o professor correto da lista.
   - Se o Professor não for registrado como aluno, o secretário deve:
     1. Inserir os dados do professor no sistema.
4. O Secretário insere as entidades nas quais o professor ministrará aulas.
5. Selecionar a opção "Confirmar Cadastro".
6. Verificar se o sistema confirma o cadastro do professor e informa o número de filiação.


### Cenário 2 - Falha ao Buscar Professor Registrado como Aluno
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Cadastrar Professor".
3. Após o sistema exibir a tela de cadastro de professores, o usuário deve:
   - Selecionar a opção "Buscar Filiado".
   - Fornecer os dados conhecidos sobre o professor.
   - Selecionar a opção "Buscar".
4. Verificar se o sistema informa que nenhum professor foi encontrado.
5. Retornar para a tela de busca para tentar outra busca.


### Cenário 3 - Dados Inválidos no Cadastro de Professor
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Cadastrar Professor".
3. Após o sistema exibir a tela de cadastro de professores, o usuário deve:
   - Inserir dados inválidos no sistema.
4. Selecionar a opção "Confirmar Cadastro".
5. Verificar se o sistema informa que dados inválidos foram fornecidos e solicita correções.
6. Retornar à tela de cadastro de professor para corrigir os dados.


### Cenário 4 - Dados Obrigatórios Não Fornecidos
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Cadastrar Professor".
3. Após o sistema exibir a tela de cadastro de professores, o usuário deve:
   - Deixar de fornecer dados obrigatórios no sistema.
4. Selecionar a opção "Confirmar Cadastro".
5. Verificar se o sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam preenchidos.
6. Retornar à tela de cadastro de professor para fornecer os dados obrigatórios.

***


# Caso de uso E6 – Atualizar Professor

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

## Tabela de Decisão


Cenário | 1 | 2 | 3 | 4
-- | -- | -- | -- | --
Professor já foi registrado | Sim | Não | Sim | Sim 
Dados Professor | Válido | Válido | Inválido | Incompleto
Pós-condição | Atualização confirmada | O sistema retorna resultados obtidos | Erro: Dados inválidos <br> Solicita correção dos dados | Erro: Dados incompletos <br> Solicita dados obrigatórios


## Roteiro de teste

### Cenário 1 - Atualização de Professor com Sucesso
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Professor".
3. Após o sistema exibir a tela de atualização de professores, o usuário deve:
   - Fornecer o número de registro do professor a ser atualizado.
4. O Sistema exibe os dados do professor.
5. O Secretário insere os novos dados do professor.
6. Selecionar a opção "Atualizar Dados".
7. Verificar se o sistema confirma a atualização dos dados do professor.


### Cenário 2 - Falha ao Buscar Professor por Número de Registro
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Professor".
3. Após o sistema exibir a tela de atualização de professores, o usuário deve:
   - Não saber o número de registro do professor.
   - Selecionar a opção "Procurar Professor".
   - Fornecer os dados conhecidos sobre o professor.
   - Selecionar a opção "Buscar".
4. Verificar se o sistema retorna uma lista de possíveis professores.
5. O Secretário seleciona o professor correto da lista.
6. O sistema exibe os dados do professor e o Secretário pode prosseguir com a atualização.


### Cenário 3 - Dados Inválidos na Atualização de Professor
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Professor".
3. Após o sistema exibir a tela de atualização de professores, o usuário deve:
   - Fornecer o número de registro do professor a ser atualizado.
4. O sistema exibe os dados do professor.
5. O Secretário insere dados inválidos nos campos de atualização.
6. Selecionar a opção "Atualizar Dados".
7. Verificar se o sistema informa que dados inválidos foram fornecidos e solicita correções.
8. Retornar à tela de atualização de professor para corrigir os dados.


### Cenário 4 - Dados Obrigatórios Não Fornecidos na Atualização
1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Professor".
3. Após o sistema exibir a tela de atualização de professores, o usuário deve:
   - Fornecer o número de registro do professor a ser atualizado.
4. O sistema exibe os dados do professor.
5. O Secretário deixa de fornecer dados obrigatórios na atualização.
6. Selecionar a opção "Atualizar Dados".
7. Verificar se o sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam preenchidos.
8. Retornar à tela de atualização de professor para fornecer os dados obrigatórios.


***


# Caso de uso E8 – Buscar Professor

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
    <td>Fluxo alternativo 4.a</td>
  </tr>
</table>

## Tabela de Decisão

Cenário | 1 | 2
-- | -- | --
Dados Professor | Encontrado | Não encontrado
Pós-condição | O sistema retorna resultados obtidos | O sistema retorna que nenhum professor foi encontrado

## Roteiro de teste

### Cenário 1 - Pesquisa de Professor com Sucesso
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Secretário seleciona a opção "Pesquisar Professor".
3. O sistema exibe a tela de busca de professores.
4. O Secretário fornece os dados que ele sabe sobre o professor.
5. O Secretário seleciona a opção "Buscar".
6. Verificar se o sistema retorna uma lista de possíveis professores que correspondem aos dados fornecidos.
7. O Secretário seleciona o professor desejado da lista.
8. O sistema exibe os dados detalhados do professor selecionado.


### Cenário 2 - Nenhum Professor Encontrado na Pesquisa
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Secretário seleciona a opção "Pesquisar Professor".
3. O sistema exibe a tela de busca de professores.
4. O Secretário fornece dados incorretos ou inexistentes sobre o professor.
5. O Secretário seleciona a opção "Buscar".
6. Verificar se o sistema informa que nenhum professor foi encontrado com os dados fornecidos.
7. O sistema retorna à tela de busca de professores para nova tentativa.


***


# Caso de uso E9 – Adicionar Entidade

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

Cenário | 1 | 2 | 3
-- | -- | -- | --
Dados Entidade | Válido | Inválido | Incompleto
Pós-condição | Cadastro confirmado | Erro: Dados inválidos <br> Solicita correção dos dados | Erro: Dados incompletos <br> Solicita preenchimento dos campos obrigatórios

## Roteiro de teste

### Cenário 1 - Cadastro de Entidade com Sucesso
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Professor informa que ministra aulas em uma entidade que ainda não está cadastrada no sistema e fornece os dados da entidade.
3. O Secretário seleciona a opção "Cadastrar Entidade".
4. O sistema exibe a tela de cadastro de entidades.
5. O Secretário insere os dados da entidade, incluindo nome, endereço, entre outros requisitos.
6. O Secretário seleciona a opção "Confirmar Cadastro".
7. Verificar se o sistema confirma o cadastro da entidade com sucesso.


### Cenário 2 - Dados Inválidos Fornecidos no Cadastro
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Professor informa dados incorretos ou inválidos sobre a entidade.
3. O Secretário seleciona a opção "Cadastrar Entidade".
4. O sistema exibe a tela de cadastro de entidades.
5. O Secretário insere os dados da entidade, mas os dados fornecidos são inválidos.
6. O Secretário seleciona a opção "Confirmar Cadastro".
7. Verificar se o sistema informa que os dados são inválidos e solicita que sejam corrigidos.
8. O Secretário corrige os dados e tenta a confirmação novamente.


### Cenário 3 - Dados Obrigatórios Não Foram Fornecidos
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Secretário seleciona a opção "Cadastrar Entidade".
3. O sistema exibe a tela de cadastro de entidades.
4. O Secretário tenta registrar a entidade, mas omite dados obrigatórios.
5. O Secretário seleciona a opção "Confirmar Cadastro".
6. Verificar se o sistema informa que dados obrigatórios não foram fornecidos e solicita que os dados ausentes sejam preenchidos.
7. O Secretário fornece os dados obrigatórios e tenta a confirmação novamente.


***


# Caso de uso E10 – Atualizar Entidade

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

## Tabela de Decisão

Cenário | 1 | 2 | 3 | 4
-- | -- | -- | -- | --
Entidade tem número de registro | Sim | Não | Sim | Sim 
Dados Entidade | Válido | Válido | Inválido | Incompleto
Pós-condição | Atualização confirmada | O sistema retorna resultados obtidos | Erro: Dados inválidos <br> Solicita correção dos dados | Erro: Dados incompletos <br> Solicita dados obrigatórios

## Roteiro de teste

### Cenário 1 - Atualização de Entidade com Sucesso
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Secretário seleciona a opção "Atualizar Entidade".
3. O sistema exibe a tela de atualização de entidades.
4. O Secretário fornece ao sistema o número de registro da entidade a ser atualizada.
5. O sistema exibe os dados da entidade a ser atualizada.
6. O Secretário fornece os novos dados da entidade.
7. O Secretário seleciona a opção "Atualizar Dados".
8. Verificar se o sistema confirma que os dados da entidade foram atualizados com sucesso.


### Cenário 2 - O Secretário Não Sabe o Número de Registro da Entidade
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Secretário seleciona a opção "Atualizar Entidade".
3. O sistema exibe a tela de atualização de entidades.
4. O Secretário não sabe o número de registro da entidade.
5. O Secretário seleciona a opção "Procurar Entidade".
6. O sistema exibe a tela de busca de entidades.
7. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade.
8. O Secretário seleciona a opção "Buscar".
9. O sistema retorna uma lista de possíveis entidades que o Secretário estava procurando.
10. O Secretário seleciona a entidade que estava procurando.
11. O sistema exibe os dados da entidade.
12. O Secretário fornece os novos dados da entidade e seleciona "Atualizar Dados".
13. Verificar se o sistema confirma que os dados da entidade foram atualizados com sucesso.


### Cenário 3 - Dados Inválidos Fornecidos no Cadastro
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Secretário seleciona a opção "Atualizar Entidade".
3. O sistema exibe a tela de atualização de entidades.
4. O Secretário fornece ao sistema o número de registro da entidade a ser atualizada.
5. O sistema exibe os dados da entidade.
6. O Secretário fornece dados inválidos para atualização .
7. O Secretário seleciona a opção "Atualizar Dados".
8. Verificar se o sistema informa que os dados são inválidos e solicita correções.


### Cenário 4 - Dados Obrigatórios Não Foram Fornecidos
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Secretário seleciona a opção "Atualizar Entidade".
3. O sistema exibe a tela de atualização de entidades.
4. O Secretário fornece ao sistema o número de registro da entidade a ser atualizada.
5. O sistema exibe os dados da entidade.
6. O Secretário omite dados obrigatórios.
7. O Secretário seleciona a opção "Atualizar Dados".
8. Verificar se o sistema informa que dados obrigatórios não foram fornecidos e solicita o preenchimento dos dados ausentes.
9. O Secretário fornece os dados obrigatórios e seleciona novamente "Atualizar Dados".
10. Verificar se o sistema confirma a atualização com sucesso.


***


# Caso de uso E12 – Buscar Entidade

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
    <td>Fluxo alternativo 4.a</td>
  </tr>
</table>

## Tabela de Decisão


Cenário | 1 | 2
-- | -- | --
Dados Entidade | Encontrados | Não encontrados
Pós-condição | O sistema retorna resultados obtidos | O sistema retorna que nenhuma entidade foi encontrada


## Roteiro de teste

### Cenário 1 - Busca de Entidade com Sucesso
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Secretário seleciona a opção "Pesquisar Entidades".
3. O sistema exibe a tela de busca de entidades.
4. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade.
5. O Secretário seleciona a opção "Buscar".
6. O sistema retorna uma lista de possíveis entidades que o Secretário estava procurando.
7. Verifique se as entidades listadas correspondem aos dados fornecidos pelo Secretário.


### Cenário 2 - Nenhuma Entidade Encontrada
1. Assegure que o sistema foi iniciado e está na tela principal.
2. O Secretário seleciona a opção "Pesquisar Entidades".
3. O sistema exibe a tela de busca de entidades.
4. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade.
5. O Secretário seleciona a opção "Buscar".
6. O sistema não encontra nenhuma entidade correspondente aos dados fornecidos.
7. O sistema informa ao Secretário que nenhuma entidade foi encontrada com os dados fornecidos.
8. O Secretário retorna para a tela de busca de entidades para tentar outra busca.