## 1. DIAGRAMA DE CASOS DE USO


![Diagrama caso de uso](https://github.com/yuripopic/Sistema-de-Judocas/blob/master/documentos/Diagrama%20de%20Casos%20de%20Uso.PNG)

## 2. ESPECIFICAÇÕES DE CASO DE USO

### Caso de uso E1 - Adicionar Aluno

| **Caso de Uso**      | E1 - Adicionar Aluno                                    |
|----------------------|--------------------------------------------------------|
| **Descrição**         | Registra dados do aluno no sistema                     |
| **Ator(es)**          | Primário: Secretário<br>Secundário: Aluno, Professor   |
| **Prioridade**        | Alta                                                   |
| **Risco**             | Baixo                                                  |
| **Pre-condições / Suposições** | 1. O secretário está com o sistema iniciado na tela principal.<br>2. A taxa de filiação já foi paga; |
| **Trigger**           | O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação; |
| **Fluxo de Eventos**  | 1. O Aluno ou Professor solicita filiação de um aluno;<br>2. O Secretário seleciona a opção “Cadastrar Aluno” do sistema;<br>3. O Sistema exibe a tela de cadastro de alunos;<br>4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado;<br>5. O Secretário insere os dados do Aluno no sistema;<br>6. O Secretário seleciona a opção “Confirmar Cadastro”;<br>7. O Sistema confirma a filiação do Aluno e fornece o número de filiado; |
| **Fluxo Alternativo** | 6.a Dados inválidos foram fornecidos<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>6.a.2 Retorna para o passo 3.<br>6.b Dados obrigatórios não foram fornecidos<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 3. |
| **Pós-condições**     | 1. O Sistema emitir carteira de filiado               |
| **Requisitos não funcionais relacionados** | E1-1. Usabilidade<br>E1-2. Confiabilidade |

***

### Caso de uso E2 – Atualizar Aluno   

| **Caso de Uso**      | E2 – Atualizar Aluno                                       |
|----------------------|-----------------------------------------------------------|
| **Descrição**         | Atualiza os dados pessoais de um aluno previamente cadastrado no sistema. |
| **Ator(es)**          | Primário: Secretário<br>Secundário: Aluno, Professor     |
| **Prioridade**        | Alta                                                      |
| **Risco**             | Baixo                                                     |
| **Pre-condições / Suposições** | 1. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema;<br>2. O secretário está com o sistema iniciado na tela principal. |
| **Trigger**           | Mudanças nos dados pessoais do Aluno são notificados ao Secretário por Professor ou Aluno. |
| **Fluxo de Eventos**  | 1. O Secretário seleciona a opção “Atualizar Aluno” no sistema;<br>2. O Sistema exibe a tela de atualização de alunos;<br>3. O Secretário fornece ao sistema o número de registro do Aluno a ser atualizado;<br>4. O Sistema exibe os dados do Aluno a ser atualizado;<br>5. O Secretário fornece os novos dados do Aluno;<br>6. O Secretário seleciona a opção “Atualizar Dados”;<br>7. O Sistema confirma a atualização dos dados do Aluno; |
| **Fluxo Alternativo** | 3.a O Secretário não sabe o número de registro do Aluno<br>3.a.1 O Secretário seleciona a opção “Procurar Aluno”<br>3.a.2 O Sistema mostra a tela de busca de alunos;<br>3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;<br>3.a.4 O Secretário seleciona a opção “Buscar”;<br>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando;<br>3.a.6 O Secretário seleciona o Aluno que está procurando<br>6.a Dados inválidos foram fornecidos<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>6.a.2 Retorna para o passo 3.<br>6.b Dados obrigatórios não foram fornecidos<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 3. |
| **Pós-condições**     | -                                                         |
| **Requisitos não funcionais relacionados** | E1-1. Usabilidade<br>E1-2. Confiabilidade |

***

### Caso de uso E4 - Buscar Aluno  

| **Caso de Uso**      | E4 - Buscar Aluno                                        |
|----------------------|---------------------------------------------------------|
| **Descrição**         | Pesquisa por alunos cadastrados no sistema             |
| **Ator(es)**          | Primário: Secretário                                    |
| **Prioridade**        | Alta                                                    |
| **Risco**             | Baixo                                                   |
| **Pre-condições / Suposições** | 1. Já existem alunos cadastrados no sistema;<br>2. O secretário já sabe qual aluno vai buscar e algumas dados sobre ele;<br>3. O secretário está com o sistema iniciado na tela principal. |
| **Trigger**           | O Secretário necessita dos dados de um aluno;<br>Atualização de aluno; |
| **Fluxo de Eventos**  | 1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema;<br>2. O Sistema exibe a tela de busca de alunos;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;<br>4. O Secretário seleciona a opção “Buscar”;<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando. |
| **Fluxo Alternativo** | 4.a O Sistema não encontrou nenhum Aluno com os dados informados<br>4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos;<br>4.a.2 Retorna para o passo 2. |
| **Pós-condições**     | -                                                       |
| **Requisitos não funcionais relacionados** | E1-1. Performance                              |


***

### Caso de uso E5 – Adicionar Professor 

| **Caso de Uso**      | E5 - Adicionar Professor                                   |
|----------------------|------------------------------------------------------------|
| **Descrição**         | Registra um professor no sistema                           |
| **Ator(es)**          | Primário: Secretário<br>Secundário: Professor              |
| **Prioridade**        | Alta                                                       |
| **Risco**             | Baixo                                                      |
| **Pre-condições / Suposições** | 1. O secretário está com o sistema iniciado na tela principal;<br>2. O Professor foi autorizado pela Federação para ministrar aulas de judô; |
| **Trigger**           | O Professor solicita ao secretário sua filiação            |
| **Fluxo de Eventos**  | 1. O Professor solicita seu cadastro;<br>2. O Secretário seleciona a opção “Cadastrar Professor” no sistema;<br>3. O Sistema exibe a tela de cadastro de professores;<br>4. Se o Professor já tem registro no Sistema como Aluno:<br>4.1 O Secretário seleciona a opção “Buscar Filiado”;<br>4.2 O Sistema mostra a tela de busca de filiados;<br>4.3 O Secretário informa os dados que sabe sobre o Professor;<br>4.4 O Secretário seleciona a opção “Buscar”;<br>4.5 O Sistema mostra uma lista de possíveis Professores;<br>4.6 O Secretário seleciona o professor que está procurando;<br>5. Senão:<br>5.1 O Secretário insere os dados do Professor ao Sistema;<br>6. O Secretário insere as Entidades em que o professor ministra aulas;<br>7. O Secretário seleciona a opção “Confirmar Cadastro”;<br>8. O Sistema confirma o cadastro do Professor e informa o número de filiado do mesmo; |
| **Fluxo Alternativo** | 4.4.a O Sistema não encontra nenhum Professor<br>4.4.a.1 O Sistema informa que não encontrou nenhum resultado para aquela busca;<br>4.4.a.2 Retorna para o passo 4.2<br>7.a Dados inválidos foram fornecidos<br>7.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>7.a.2 Retorna para o passo 3.<br>7.b Dados obrigatórios não foram fornecidos<br>7.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>7.b.2 Retorna para o passo 3. |
| **Pós-condições**     | -                                                          |
| **Requisitos não funcionais relacionados** | E1-1. Usabilidade<br>E1-2. Confiabilidade |

***

### Caso de uso E6 – Atualizar Professor

| **Caso de Uso**      | E6 - Atualizar Professor                                   |
|----------------------|------------------------------------------------------------|
| **Descrição**         | Atualiza os dados pessoais de um professor previamente cadastrado no sistema |
| **Ator(es)**          | Primário: Secretário<br>Secundário: Professor              |
| **Prioridade**        | Alta                                                       |
| **Risco**             | Baixo                                                      |
| **Pre-condições / Suposições** | 1. O Secretário sabe o número de registro do Professor, ou sabe outras informações para que possa localizá-lo no sistema;<br>2. O Secretário está com o sistema iniciado na tela principal. |
| **Trigger**           | Mudanças nos dados pessoais do Professor são notificados ao Secretário pelo mesmo. |
| **Fluxo de Eventos**  | 1. O Secretário seleciona a opção “Atualizar Professor” no sistema;<br>2. O Sistema exibe a tela de atualização de professores;<br>3. O Secretário fornece ao sistema o número de registro do Professor a ser atualizado;<br>4. O Sistema exibe os dados do Professor a ser atualizado;<br>5. O Secretário fornece os novos dados do Professor;<br>6. O Secretário seleciona a opção “Atualizar Dados”;<br>7. O Sistema confirma a atualização dos dados do Professor. |
| **Fluxo Alternativo** | 3.a O Secretário não sabe o número de registro do Professor<br>3.a.1 O Secretário seleciona a opção “Procurar Professor”;<br>3.a.2 O Sistema mostra a tela de busca de professores;<br>3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;<br>3.a.4 O Secretário seleciona a opção “Buscar”;<br>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando;<br>3.a.6 O Secretário seleciona o Professor que está procurando.<br>6.a Dados inválidos foram fornecidos<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>6.a.2 Retorna para o passo 3.<br>6.b Dados obrigatórios não foram fornecidos<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 3. |
| **Pós-condições**     | -                                                          |
| **Requisitos não funcionais relacionados** | E1-1. Usabilidade<br>E1-2. Confiabilidade |

***

### Caso de uso E8 – Buscar Professor

| **Caso de Uso**      | E5 - Buscar Professor                                     |
|----------------------|-----------------------------------------------------------|
| **Descrição**         | Pesquisa por professores cadastrados no sistema         |
| **Ator(es)**          | Primário: Secretário                                     |
| **Prioridade**        | Alta                                                      |
| **Risco**             | Baixo                                                     |
| **Pre-condições / Suposições** | 1. Já existem professores cadastrados no sistema;<br>2. O secretário já sabe qual professor vai buscar e algumas informações sobre ele;<br>3. O secretário está com o sistema iniciado na tela principal. |
| **Trigger**           | O Secretário necessita dos dados de um professor; Atualização de professor |
| **Fluxo de Eventos**  | 1. O Secretário seleciona a opção “Pesquisar Professor” no sistema;<br>2. O Sistema exibe a tela de busca de professores;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;<br>4. O Secretário seleciona a opção “Buscar”;<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando. |
| **Fluxo Alternativo** | 4.a O Sistema não encontrou nenhum Professor com os dados informados<br>4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos;<br>4.a.2 Retorna para o passo 2. |
| **Pós-condições**     | -                                                         |
| **Requisitos não funcionais relacionados** | E1-1. Performance |

***

### Caso de uso E9 – Adicionar Entidade

| **Caso de Uso**      | E7 - Adicionar Entidade                                    |
|----------------------|------------------------------------------------------------|
| **Descrição**         | Registra uma Entidade no sistema                           |
| **Ator(es)**          | Primário: Secretário                                       |
| **Prioridade**        | Alta                                                       |
| **Risco**             | Baixo                                                      |
| **Pre-condições / Suposições** | 1. O secretário está com o sistema iniciado na tela principal. |
| **Trigger**           | Uma nova entidade oferecer prática de Judô                 |
| **Fluxo de Eventos**  | 1. O Professor informa que ministra aulas em uma entidade que ainda não está cadastrada no sistema e fornece-lhe os dados sobre a Entidade;<br>2. O Secretário seleciona a opção “Cadastrar Entidade” no sistema;<br>3. O Sistema exibe a tela de cadastro de entidades;<br>4. O Secretário insere os dados da Entidade no Sistema;<br>5. O Secretário seleciona a opção “Confirmar Cadastro”;<br>6. O Sistema confirma o cadastro da Entidade. |
| **Fluxo Alternativo** | 5.a Dados inválidos foram fornecidos<br>5.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>5.a.2 Retorna para o passo 3.<br>5.b Dados obrigatórios não foram fornecidos<br>5.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>5.b.2 Retorna para o passo 3. |
| **Pós-condições**     | -                                                          |
| **Requisitos não funcionais relacionados** | E1-1. Usabilidade<br>E1-2. Confiabilidade |

***

### Caso de uso E10 – Atualizar Entidade

| **Caso de Uso**      | E10 - Atualizar Entidade                                 |
|----------------------|---------------------------------------------------------|
| **Descrição**         | Atualiza os dados de uma Entidade previamente cadastrada no sistema. |
| **Ator(es)**          | Primário: Secretário                                    |
| **Prioridade**        | Alta                                                    |
| **Risco**             | Baixo                                                   |
| **Pre-condições / Suposições** | 1. O Secretário está com o sistema iniciado na tela principal. |
| **Trigger**           | Mudanças nos dados da Entidade são notificados ao Secretário. |
| **Fluxo de Eventos**  | 1. O Secretário seleciona a opção “Atualizar Entidade” no sistema;<br>2. O Sistema exibe a tela de atualização de entidades;<br>3. O Secretário fornece ao sistema o número de registro da Entidade a ser atualizada;<br>4. O Sistema exibe os dados da Entidade a ser atualizada;<br>5. O Secretário fornece os novos dados da Entidade;<br>6. O Secretário seleciona a opção “Atualizar Dados”;<br>7. O Sistema confirma a atualização dos dados da Entidade; |
| **Fluxo Alternativo** | 3.a O Secretário não sabe o número de registro da Entidade<br>3.a.1 O Secretário seleciona a opção “Procurar Entidade”;<br>3.a.2 O Sistema mostra a tela de busca de entidades;<br>3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;<br>3.a.4 O Secretário seleciona a opção “Buscar”;<br>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando;<br>3.a.6 O Secretário seleciona a Entidade que está procurando.<br>6.a Dados inválidos foram fornecidos<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>6.a.2 Retorna para o passo 3.<br>6.b Dados obrigatórios não foram fornecidos<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 3. |
| **Pós-condições**     | -                                                       |
| **Requisitos não funcionais relacionados** | E1-1. Usabilidade<br>E1-2. Integridade de Dados |

***

### Caso de uso E12 – Buscar Entidade

| **Caso de Uso**      | E12 - Buscar Entidade                                      |
|----------------------|-----------------------------------------------------------|
| **Descrição**         | Pesquisa por entidades cadastradas no sistema            |
| **Ator(es)**          | Primário: Secretário                                      |
| **Prioridade**        | Alta                                                      |
| **Risco**             | Baixo                                                     |
| **Pre-condições / Suposições** | 1. Já existem entidades cadastradas no sistema;<br>2. O secretário já sabe qual entidade vai buscar e algumas dados sobre ela;<br>3. O secretário está com o sistema iniciado na tela principal. |
| **Trigger**           | O Secretário necessita dos dados de uma entidade;<br>Atualização de entidade |
| **Fluxo de Eventos**  | 1. O Secretário seleciona a opção “Pesquisar Entidades” no sistema;<br>2. O Sistema exibe a tela de busca de entidades;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;<br>4. O Secretário seleciona a opção “Buscar”;<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando. |
| **Fluxo Alternativo** | 4.a O Sistema não encontrou nenhuma Entidade com os dados informados<br>4.a.1 O Sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos;<br>4.a.2 Retorna para o passo 2. |
| **Pós-condições**     | -                                                         |
| **Requisitos não funcionais relacionados** | E1-1. Performance |


