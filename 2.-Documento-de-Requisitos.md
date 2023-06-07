## 1. Introdução

### 1.1 Propósito do documento
Este documento propõe a especificação dos requisitos do sistema DevTeamTask, o qual é um sistema para o gerenciamento de tarefas em um time de desenvolvimento de software.

### 1.2 Escopo do produto
O sistema tem como objetivo auxiliar o gerenciamento de tarefas em um time de desenvolvimento de software de forma online e colaborativa.

### 1.3 Visão geral do documento
Este documento apresenta uma visão geral do sistema, descrevendo suas funcionalidades e delimitações de requisitos, seja pelo contexto no qual será aplicado ou por questões de segurança.

### 2 Descrição Geral
O sistema auxilia o gerenciamento de tarefas, no qual somente o líder da equipe de desenvolvimento poderá criar e/ou excluir um projeto. As tarefas dentro de cada projeto poderão ser subdivididas em períodos de tempo. As atividades dentro do projeto poderão ser mantidas tanto pelos administradores do projeto quanto pela equipe de desenvolvimento.

### 2.1 Perspectiva do Produto
O sistema opera de forma distribuída em que conterá uma máquina-servidor que contém duas aplicações sendo executadas. 

Aplicação 1º back: Nessa aplicação seu objetivo será manter o acesso ao banco de dados, disponibilizar acesso às informações aos usuários através de uma api. O acesso às informações será controlado de acordo com usuários autenticados e permissões. 

Aplicação 2º front: Nessa aplicação estará contido toda parte visual da aplicação em que servirá aos usuários páginas web totalmente hidratadas ou não. Será incluso funcionalidades extras como por exemplo efetuar a chamada a api externas para efetuar autenticação através do google e/ou github. Essa aplicação ainda fará uso de funcionalidades do próprio browser do usuário, como por exemplo o cookies e local storages, para melhor performance e experiência do usuário.

### 2.2 Restrições Gerais
Para acessar o sistema, cada paciente terá que fazer seu cadastro no sistema. O Administrador terá acesso somente  às funcionalidades de gerenciamento de cadastro dos funcionários. Os Médicos e Atendentes terão acesso aos dados dos pacientes, mas somente os médicos poderão visualizar informações das consultas e gerarem relatórios.

## 3 Requisitos
### 3.1 Requisitos Funcionais

#### [RF001] - O sistema deve conceder a funcionalidade de criar, atualizar e deletar projetos

**Detalhes:** <br/>
Dados para criação de um projeto:
* Id
* Nome
* Data final
* Estado (In Progress - Finished)
* Logo
* Dono do produto
* Lista de colaboradores
* Tags
* Status
* Notas de eventos

**Restrições:** <br/>
O dono do projeto e os colaboradores só poderão visualizaram os dados gerais do projeto na sua lista de projetos

**Responsável:** <br/>
Líder

**Importância:** <br/>
- [x] Obrigatório
- [ ] Importante
- [ ] Desejável

***
#### [RF002] - O sistema deve permitir a visualização dos dados do projeto

**Detalhes:** <br/>
Todos os usuários dentro do sistema podem ter acesso a esta funcionalidade, contando que esteja dentro do projeto. Seja o usuário **líder**, **dono** ou **colaborador**

**Restrições:** <br/>
Exibir as informações do projeto somente para usuários que estejam incluso nele em algum cargo 

**Responsável:** <br/>
Todos os usuários dentro do projeto 

**Importância:** <br/>
- [x] Obrigatório
- [ ] Importante
- [ ] Desejável

***

#### [RF003] - Usuários dentro do sistema devem possuir um registro  - Cadastro de usuários

**Detalhes:** <br/>
Novos usuários dentro do sistema devem informar as seguintes informações pessoais: 
* Nome completo
* Username
* E-mail
* Número de telefone
* Senha

**Responsável:** <br/>
Todos os usuários dentro do projeto 

**Importância:** <br/>
- [x] Obrigatório
- [ ] Importante
- [ ] Desejável

***

[RF004] - Atualização e visualização de dados de usuários dentro do sistema

**Detalhes:** <br/>
Na tela de perfil/dados do usuário, o sistema deve prover ao usuário atualizar as seguintes informações: 

* Número de telefone
* Foto
* Senha
* Estado de notificação
* Estado de conta
* Exclusão da conta

**Responsável:** <br/>
Todos os usuários do sistema

**Importância:** <br/>
- [x] Obrigatório
- [ ] Importante
- [ ] Desejável

***

#### [RF005] - O sistema deve permitir o usuário redefinir sua senha fora do sistema

**Detalhes:** <br/>
Usuário deve informar seu email de cadastro e no prazo máximo de 1 hora, usuário pode redefinir sua senha no front da aplicação

**Restrições:** <br/>
Caso o tempo de acesso de redefinição de senha expire, o usuário deve ser redirecionado para a tela de link expirado, e  caso queira pode tentar novamente

**Responsável:** <br/>
Todos os usuários dentro de um projeto

**Importância:** <br/>
- [x] Obrigatório
- [ ] Importante
- [ ] Desejável

***

|RF006   | Usuários dentro de um projeto poderão manter tarefas  |
|---|---|
| **Detalhes**  | As informações necessárias para a criação de uma tarefa dentro de um projeto segue: <ul><li>nome</li><li>Descrição</li><li>Status</li><li>Tag</li><li>Atribuir à</li><li>Prioridade</li><li>Criado por</li><li>Data de criação</li><li>Data de atualização</li></ul>  O usuário pode optar adicionar a tarefa tanto no projeto quanto na sprint ativa do projeto caso exista |
| **Restrições**  | A lista de tags, status e colaboradores deve ser restrita somente aos dados existentes no projeto; <br /><br /> Somente criar tarefas se existir um projeto; |
| **Responsável**  | Todos os usuários do projeto  |
| **Importância**  | **[ X ] Obrigatório** [  ] Importante  [  ] Desejável |

|RF001   | Líder do projeto deve poder convidar membros para a equipe de desenvolvimento.  |
|---|---|
| **Detalhes**  |   |
| **Restrições**  |   |
| **Responsável**  |   |
| **Importância**  | **[ X ] Obrigatório** [  ] Importante  [  ] Desejável |

|RF001   | Líder do projeto deve poder convidar membros para a equipe de desenvolvimento.  |
|---|---|
| **Detalhes**  |   |
| **Restrições**  |   |
| **Responsável**  |   |
| **Importância**  | **[ X ] Obrigatório** [  ] Importante  [  ] Desejável |

|RF001   | Líder do projeto deve poder convidar membros para a equipe de desenvolvimento.  |
|---|---|
| **Detalhes**  |   |
| **Restrições**  |   |
| **Responsável**  |   |
| **Importância**  | **[ X ] Obrigatório** [  ] Importante  [  ] Desejável |

|RF001   | Líder do projeto deve poder convidar membros para a equipe de desenvolvimento.  |
|---|---|
| **Detalhes**  |   |
| **Restrições**  |   |
| **Responsável**  |   |
| **Importância**  | **[ X ] Obrigatório** [  ] Importante  [  ] Desejável |

|RF001   | Líder do projeto deve poder convidar membros para a equipe de desenvolvimento.  |
|---|---|
| **Detalhes**  |   |
| **Restrições**  |   |
| **Responsável**  |   |
| **Importância**  | **[ X ] Obrigatório** [  ] Importante  [  ] Desejável |

### 3.1 Requisitos não Funcionais

|RF001   | Líder do projeto deve poder convidar membros para a equipe de desenvolvimento.  |
|---|---|
| **Detalhes**  |   |
| **Importância**  | **[ X ] Obrigatório** [  ] Importante  [  ] Desejável |
