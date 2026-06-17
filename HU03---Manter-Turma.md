# [HU‐03 ‐ Manter turma]
* Escola Estadual Maria de Lourde Oliveira
* Projeto: OCOSIS (Sistema de Ocorrencias)
* Cliente: Direção
* Documento: História de usuário
* Título: HU-03 - Manter turma
* Autor(a): Karlos / Brayan
* Data: Belo Horizonte, 11/06/2026.

## 1. Descrição

História de usuário (HU) que permite ao administrador cadastrar, alterar ou excluir turmas.

## 2. História de usuário

- **Eu** diretor/vice-diretor
- **Quero** cadastrar turmas
- **Para** vincular alunos a elas

### 2.1. Atores
Diretor/Vice-diretor

### 2.2. Formas de acesso

O software executará localmente.

## 3. Critérios de aceitação, regras, validação e definições de tela

### 3.1. Critérios de aceitação
| Critério | Descrição |
|:---------| :--- |
| CA01     | Autenticação de perfil autorizado - Dado que sou um usuario com perfil "diretor" ou "vice_diretor", eu posso cadastrar as turmas na tela cadastro-turma depois do sistema autenticar minhas crendenciais na tela de login.|
| CA02     | Verificação de existencia de turma - Não pode-se cadastrar uma turma que já exista no sistema no mesmo ano , simestre letivo.|
| CA03     | Validação de campos obrigatorios - Dado que estou no modal de cadastro não posso dar uploud da turma criada se seus campos estiverem vazios ou preenchidos de forma incorreta. |
| CA04     | **Cadastro de Turma com Dados Válidos** - Dado que sou um administrador logado, quando preencho o formulário de nova turma com nome, ano letivo, turno e capacidade máxima, e clico em "Salvar", então o sistema deve registrar a turma e exibir uma mensagem de sucesso. |
| CA05     | **Prevenção de Duplicidade** - Dado que tento cadastrar uma turma com um nome que já existe para o mesmo ano letivo, quando clico em "Salvar", então o sistema deve impedir a criação e informar que a turma já está cadastrada. |
| CA06     | **Edição de Informações** - Dado que existe uma turma cadastrada, quando altero as informações permitidas e clico em "Atualizar", então o sistema deve persistir as novas alterações e atualizar a listagem. |
| CA07     | **Bloqueio de Exclusão com Vínculo** - Dado que uma turma possui alunos matriculados, quando tento deletar esta turma, então o sistema deve impedir a exclusão e exibir um alerta informando que não é possível remover turmas com alunos ativos. |
| CA08     | **Filtros na Listagem** - Dado que estou na tela de consulta de turmas, quando aplico o filtro por "Ano Letivo" ou "Turno", então o sistema deve exibir apenas os registros que correspondam aos critérios selecionados. |

### 3.2. Regras de negócio e validação
| Regra                                         | Descrição |
|:----------------------------------------------| :--- |
| RFU - 006 - Tela de cadastro-Turma            | O sistema deverá possuir uma tela de criação de turma com:<br>1) Com uma listagem das turmas existentes que tera 4 colunas: Ano, Cod(ex: 3reg1), tipo(regular, EJA, tecnico e integral),ações(editar e excluir); com filtros como ano, turma e simestre;botão "nova turma" que abre o modal de cadastro da turma que precisa ser preenchido "ano + semestre", cod e tipo.|
| RN05 - Aviso de erro do preenchimento         | Quando o diretor errar na hora de preencher os campos no cadastro da turma o sistema deve emitir um alert com a seguinte mensagem "Campo [nome do campo] Preenchido incorretamente, conferira as informações devidamente".|
| RN06 - Exibição de turma                      | O sistema deve exibir as turmas do banco de bancos que estejam vazias de alunos ou não, em ordem de criação.|
| RN07 -  Limite de Capacidade                  |  O sistema deve validar se o número de alunos matriculados em uma turma nunca ultrapassa a "Capacidade Máxima" definida no cadastro. |
| RN08 - Ano Letivo Único                       | Uma turma deve ser vinculada obrigatoriamente a um ano letivo. O sistema não deve permitir que a mesma turma exista em dois anos diferentes sem o respectivo cadastro de ano. |
| RN09 - Dependência de Professores/Disciplinas |  A exclusão de um registro de turma só será permitida se não houver vínculos ativos com professores ou grades de horários. |
| RN10 - Formato do Código da Turma             | O código da turma deve seguir um padrão alfanumérico definido pelo sistema (ex: ANO-TURMA-TURNO), impedindo duplicidade global. |
| RN11 - Status de Turma   | As turmas devem possuir um status ("Ativa", "Encerrada", "Suspensa"). Turmas com status "Encerrada" não podem sofrer alterações ou novas matrículas. |


### 3.3. Telas

ALTERAR TELA

![HU0X_MANTER_TURMA.png](imagens/HU0X_MANTER_TURMA.png)

### 3.4. Descrição dos campos

## 4. Modelo de dados

### 4.1. Outros diagramas


## 6. Revisões e aprovações do documento
| Autor | Turma | Data | Descrição |
| :--- | :--- | :--- | :--- |
| Karlos  | Tec Info 2026 | 11/06/2026 | Elaboração HU|

| Revisor         | Órgão | Data       | Descrição |
|:----------------| :--- |:-----------| :--- |
| Brayan Henrique | Tec Info 2026 | 11/06/2026 | Revisou a HU|
| Fabiana        |  | 16/06/2026 | Revisou a HU|

| Aprovador | Órgão | Aprovado | Observações |
| :--- | :--- | :--- | :--- |
| | | | |