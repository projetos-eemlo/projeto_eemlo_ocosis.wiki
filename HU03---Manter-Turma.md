# [HU‐03 ‐ Manter turma]
* Escola Estadual Maria de Lourde Oliveira
* Projeto: OCOSIS (Sistema de Ocorrencias)
* Cliente: Direção
* Documento: História de usuário
* Título: HU-03 - Manter turma
* Autor(a): Fabiana J Santos
* Data: Belo Horizonte, 29/05/2026.

## 1. Descrição

História de usuário (HU) que permite ao administrador cadastrar, alterar ou excluir turmas.

## 2. História de usuário

*Eu* diretor/vice-diretor

*Quero* cadastrar turmas

*Para* vincular alunos a elas

### 2.1. Atores
Diretor/Vice-diretor

### 2.2. Formas de acesso

O software executará localmente


## 3. Critérios de aceitação, regras, validação e definições de tela

### 3.1. Critérios de aceitação
| Critério | Descrição |
| :--- | :--- |
| CA01 | Autenticação de perfil autorizado - Dado que sou um usuario com perfil "diretor" ou "vice_diretor", eu posso cadastrar as turmas na tela cadastro-turma depois do sistema autenticar minhas crendenciais na tela de login.|
| CA02 | Verificação de existencia de turma - Não pode-se cadastrar uma turma que já exista no sistema no mesmo ano , simestre letivo.|
| CA03 | Validação de campos obrigatorios - Dado que estou no modal de cadastro não posso dar uploud da turma criada se seus campos estiverem vazios ou preenchidos de forma incorreta. |

### 3.2. Regras de negócio e validação
| Regra | Descrição |
| :--- | :--- |
| RFU - 006 - Tela de cadastro-Turma| O sistema deverá possuir uma tela de criação de turma com:<br>1) Com uma listagem das turmas existentes que tera 4 colunas: Ano, Cod(ex: 3reg1), tipo(regular, EJA, tecnico e integral),ações(editar e excluir); com filtros como ano, turma e simestre;botão "nova turma" que abre o modal de cadastro da turma que precisa ser preenchido "ano + semestre", cod e tipo.|
| RNU - 005 - Aviso de erro do preenchimento | Quando o diretor errar na hora de preencher os campos no cadastro da turma o sistema deve emitir um alert com a seguinte mensagem "Campo [nome do campo] Preenchido incorretamente, conferira as informações devidamente".|
| RNU - 006 - Exibição de turma | O sistema deve exibir as turmas do banco de bancos que estejam vazias de alunos ou não, em ordem de criação.|

### 3.3. Telas

Contruir telas


### 3.4. Descrição dos campos

## 4. Modelo de dados

### 4.1. Outros diagramas


## 6. Revisões e aprovações do documento
| Autor | Turma | Data | Descrição |
| :--- | :--- | :--- | :--- |
| Karlos  | Tec Info 2026 | 11/06/2026 | Elaboração HU|

| Revisor | Órgão | Data | Descrição |
| :--- | :--- | :--- | :--- |
| Brayan Henrique| Tec Info 2026 | 11/06/2026 | Revisou a HU|

| Aprovador | Órgão | Aprovado | Observações |
| :--- | :--- | :--- | :--- |
| | | | |