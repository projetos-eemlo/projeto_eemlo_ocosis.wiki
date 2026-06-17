# [HU‐03 ‐ Autenticação de Usuários]

* Escola Estadual Maria de Lourde Oliveira
* Projeto: OCOSIS (Sistema de Ocorrencias)
* Cliente: Direção
* Documento: História de usuário
* Título: HU-02 - Manter Usuários
* Autor(a): Fabiana Santos
* Data: Belo Horizonte, 16/06/2026.

## 1. Descrição

História de usuário (HU) que permite ao administrador cadastrar usuários e perfis que terão autorização para gerir os cadastros.

## 2. História de usuário

### 2.1. Atores

- **Eu** diretor
- **Quero** cadastrar, alterar ou excluir usuarios
- **Para** que os usuários possam acessar o sistema de ocorrencias

### 2.2. Formas de acesso

O software executará localmente.

## 3. Critérios de aceitação, regras, validação e definições de tela

### 3.1. Critérios de aceitação

| Critério | Descrição |
| :--- | :--- |
| **CA01** | **Cadastro de Funcionário com Sucesso** - Dado que sou um usuário autorizado na tela de Cadastro de Usuário, quando preencho os campos "Nome Completo", "Cargo / Permissão" e "Senha" corretamente e clico em "Cadastrar", então o sistema deve salvar o novo funcionário e exibir uma mensagem de sucesso. |
| **CA02** | **Obrigatoriedade de Campos** - Dado que estou no formulário de cadastro, quando deixo um ou mais campos vazios e clico em "Cadastrar", então o sistema deve impedir o envio, destacar os campos pendentes em vermelho e exibir uma mensagem de aviso. |
| **CA03** | **Mascaramento de Senha** - Dado que estou digitando no campo "Senha", quando insiro os caracteres, então o sistema deve ocultar o texto digitado (exibindo asteriscos ou pontos) por motivos de segurança. |
| **CA04** | **Navegação do Menu Superior** - Dado que estou na tela atual, quando clico em qualquer uma das opções da barra azul (1. Login, 3. Nova Ocorrência, 4. Pesquisa e Turmas, 5. Perfil do Aluno), então o sistema deve me redirecionar imediatamente para a respectiva tela selecionada. |

### 3.2.  Regras de Negócio e Validação

| Regra | Descrição |
| :--- | :--- |
| **RN01** | **Nível de Permissão** - O campo "Cargo / Permissão" deve ditar o nível de acesso do funcionário no sistema (ex: "Direção (Acesso Total)" concede privilégios administrativos globais). |
| **RN02** | **Complexidade de Senha** - O campo "Senha" deve exigir um limite mínimo de caracteres (ex: mínimo de 6 caracteres) para garantir a segurança da conta do funcionário. |
| **RN03** | **Prevenção de Duplicidade** - O sistema não deve permitir o cadastro de dois funcionários com o mesmo nome completo e mesmo cargo para evitar conflitos de identidade no sistema escolar. |
| **RN04** | **Estado do Botão Cadastrar** - O botão "Cadastrar" deve permanecer visualmente desabilitado (cinza) até que todos os campos obrigatórios possuam dados inseridos. |

### 3.3. Telas

![cad_usu.png](imagens/cad_usu.png)

### 3.4. Descrição dos campos

## 4. Modelo de dados

### 4.1. Outros diagramas

## 6. Revisões e aprovações do documento
| Autor | Turma | Data       | Descrição |
| :--- | :--- |:-----------| :--- |
| Fabiana Santos | Tec Info 2026 | 16/06/2026 | Elaboração da HU. |

| Revisor | Órgão | Data | Descrição |
| :--- | :--- | :--- | :--- |
|  |  | |  |
| | | | |

| Aprovador | Órgão | Aprovado | Observações |
| :--- | :--- | :--- | :--- |
| | | | |