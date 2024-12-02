# 1 Introdução

## 1.1 Propósito
Este documento define os requisitos específicos para o Sistema para a Federação Piauiense de Judô e detalha as especificações das funcionalidades, capacidades, atributos críticos e outras características do sistema proposto.

## 1.2 Escopo
O sistema proposto irá ajudar na parte administrativa da Federação Piauiense de Judô (FPIJ), sendo responsável por manter dados cadastrais de alunos e professores filiados à mesma, bem como das entidades e outras instituições que oferecem prática de Judô no estado do Piauí. Será responsável também por gerenciar e emitir a carteira de filiado da Federação.  
Atualmente, a FPIJ utiliza um banco de dados desenvolvido com a tecnologia Microsoft Access que armazena o registro dos filiados da federação. Este projeto visa realizar uma remodelagem do sistema existente e a migração dos dados já existentes, minimizando a inconsistência e a redundância de dados do sistema atual.

## 1.3 Stakeholders Principais
Durante as entrevistas foram identificados os seguintes stakeholders:

- Presidente da Federação Piauiense de Judô
- Secretário da Federação Piauiense de Judô
- Atletas e professores filiados à Federação

## 1.4 Acrônimos e Abreviações

| Acrônimos/Abreviação | Termo Expandido                            |
|----------------------|-------------------------------------------|
| FPIJ                 | Federação Piauiense de Judô do Piauí       |
| SGBD                 | Sistema Gerenciador de Banco de Dados      |
| RF                   | Requisito Funcional                        |
| RNF                  | Requisito Não Funcional                    |
| Banco de Dados Embarcado | Banco de dados embutido na aplicação, sem a necessidade de uma instalação à parte  |
| GUI                  | Interface Gráfica de Usuário (Graphic User Interface) |

# 2 Restrições

## 2.1 Restrições de Equipe e Processo de Desenvolvimento
A equipe é composta por apenas dois desenvolvedores, que serão responsáveis pelo projeto do sistema, administração do banco de dados e implementação do sistema.

## 2.2 Restrições Ambientais e de Tecnologia
Devido à limitação de recursos financeiros da Federação, a implementação do sistema deverá ser baseada em software livre.

## 2.3 Restrições de Entrega e Implantação
Deve-se preferir a utilização de um SGBD embarcado, para que o usuário não precise instalar e configurar o banco de dados separadamente da aplicação.

# 3 Riscos

## 3.1 Riscos Tecnológicos
Os principais riscos envolvem a migração de dados, com potenciais conflitos de generalização e de tipos de dados, considerando que a aplicação atual é baseada no Microsoft Access. O sistema proposto deverá utilizar um SGBD livre adequado às necessidades da Federação. A adaptação pode impactar o prazo de entrega.

## 3.2 Riscos de Habilidades e Recursos
Embora os desenvolvedores tenham familiaridade com Java, eles não têm experiência prévia em migração de dados de tabelas não normalizadas.

# 4 Requisitos Funcionais

## 4.1 Funcionalidades Principais

### 4.1.1 Características Essenciais
- Cadastro de Alunos (Inserção, Atualização, Busca e Deleção)
- Cadastro de Professores (Inserção, Atualização, Busca e Deleção)
- Cadastro de Entidades (Inserção, Atualização, Busca e Deleção)

### 4.1.2 Características de Alto Valor
- Emissão de relatórios de Alunos, Entidades e Professores
- Emissão da Carteira de Filiado
- Relatório de aniversariantes do mês

## 4.2 Atores

| Nome do Ator | Descrição |
|--------------|-----------|
| **Secretário** | Utiliza o sistema para cadastrar alunos, professores, entidades e emitir carteiras de filiados. |
| **Professor**  | Fornece dados ao Secretário para cadastro e recebe a carteira de filiado. |
| **Aluno**      | Fornece dados ao Secretário para cadastro e recebe a carteira de filiado. |

### 4.2.1 Ator: Secretário
Responsável pelo uso direto do sistema. Requer nível de escolaridade equivalente ao Ensino Médio e familiaridade com o sistema operacional Microsoft Windows.

### 4.2.2 Ator: Professor
Fornece informações para cadastro, sem interação direta com o sistema.

### 4.2.3 Ator: Aluno
Fornece informações para cadastro, sem interação direta com o sistema.

## 4.3 Casos de Uso

Nome do Caso de Uso | Prioridade | Nº | Descrição
-- | -- | -- | --
Adicionar Aluno | E | 1 | Este caso de uso permite ao Secretário adicionar um novo aluno no sistema
Atualizar Aluno | E | 2 | Este caso de uso permite ao Secretário atualizar os dados de um aluno
Apagar Aluno | E | 3 | Este caso de uso permite ao Secretário apagar do sistema o registro de um aluno
Buscar Aluno | E | 4 | Este caso de uso permite ao Secretário buscar dados de alunos a partir de seu número de registro
Adicionar Professor | E | 5 | Este caso de uso permite ao Secretário adicionar um novo professor no sistema
Atualizar Professor | E | 6 | Este caso de uso permite ao Secretário atualizar os dados de um professor
Apagar Professor | E | 7 | Este caso de uso permite ao Secretário apagar do sistema o registro de um professor
Buscar Professor | E | 8 | Este caso de uso permite ao Secretário buscar dados de professor a partir de seu número de registro
Adicionar Entidade | E | 9 | Este caso de uso permite ao Secretário adicionar uma nova entidade no sistema
Atualizar Entidade | E | 10 | Este caso de uso permite ao Secretário atualizar os dados de uma entidade
Apagar Entidade | E | 11 | Este caso de uso permite ao Secretário apagar do sistema o registro de uma entidade
Buscar Entidade | E | 12 | Este caso de uso permite ao Secretário buscar dados de uma entidade a partir de seu CNPJ
Emitir Relatórios | H | 13 | Permite emitir relatórios referentes a Alunos, Professores e Entidades
Emitir Carteira de Filiado | H | 14 | Permite emissão de primeira ou segunda via da carteira de filiado(Professor ou Aluno)
Relatório de Aniversariantes | H | 15 | Permite a emissão de relatório do filiados que aniversariam no mês corrente

## 4.4 Aplicações

| Nome da Aplicação | Descrição |
|-------------------|-----------|
| FPIJ-App          | Aplicação desktop para gerenciar filiados e entidades.|
| FPIJ-App          | Utiliza   os Casos de Uso: E1, E2, E3, E4, E5, E6, E7, E8, E9, E10, E11, E12, H13, H14, H15|

## 4.5 Requisitos Detalhados de Casos de Uso

| Cód. do Requisito | Descrição |
|-------------------|-----------|
| E1-1 | Permite ao Secretário inserir, buscar, editar e deletar Alunos. |
| E2-1 | Permite ao Secretário inserir, buscar, editar e deletar Professores. |
| E3-1 | Permite ao Secretário inserir, buscar, editar e deletar Entidades. |

# 5 Requisitos Não-Funcionais

Este sistema não demanda grande capacidade de processamento.

| Cód. do Requisito | Descrição |
|-------------------|-----------|
| E1-101            | jklç      |
