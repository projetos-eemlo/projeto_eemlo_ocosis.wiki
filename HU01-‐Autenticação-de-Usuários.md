# [HU‐01 ‐ Autenticação de Usuários]
* Escola Estadual Maria de Lourde Oliveira
* Projeto: OCOSIS (Sistema de Ocorrencias)
* Cliente: Direção
* Documento: História de usuário
* Título: HU-01 - Autenticação de Usuários
* Autor(a): Fabiana J Santos
* Data: Belo Horizonte, 29/05/2026.

## 1. Descrição

História de usuário (HU) que permite ao administrador, cujo acesso e permissões variam de acordo com o perfil ao qual estão vínculados, logar no
sistema e ter autorização para gerir os cadastros.

## 2. História de usuário

- **Eu** diretor
- **Quero** acessar o sistema
- **Para** cadastrar ocorrencias relacionadas alunos

### 2.1. Atores
Diretor/ Vice-diretor

### 2.2. Formas de acesso

O software executará localmente.

## 3. Critérios de aceitação, regras, validação e definições de tela

### 3.1. Critérios de aceitação
| Critério | Descrição |
| :--- | :--- |
|CA01| Autenticação de Perfil Autorizado - Dado que sou um usuário com o perfil de "Diretor" ou "Vice-diretor",Quando insiro minhas credenciais válidas na tela de login e clico em "Entrar",Então o sistema deve me autenticar com sucesso e me redirecionar para a tela de cadastro de ocorrências.
|CA02| Bloqueio de Credenciais Inválidas - Dado que estou na tela de login,Quando insiro um usuário ou senha incorretos e clico em "Entrar",Então o sistema deve exibir a mensagem de erro: "Usuário ou senha incorretos" e me manter na tela de login.
|CA03| Validação de Campos Obrigatórios - Dado que estou na tela de login,Quando tento clicar em "Entrar" deixando o campo de usuário ou o campo de senha em branco,Então o sistema deve destacar o campo vazio em vermelho e exibir o alerta: "Este campo é obrigatório".
|CA04| Restrição de Acesso por Perfil - Dado que um usuário com outro perfil não autorizado (ex: Aluno) tenta fazer login,Quando o login for submetido,Então o sistema deve bloquear o acesso às telas da direção e exibir a mensagem: "Acesso restrito. Perfil não autorizado para esta aplicação."
|CA05|Segurança de Senha Oculta - Dado que estou digitando a minha senha no campo correspondente,Quando os caracteres são inseridos,Então o sistema deve ocultá-los por padrão (usando asteriscos * ou pontos •), disponibilizando um ícone de "olho" para alternar a visibilidade.

### 3.2. Regras de negócio e validação
| Regra | Descrição |
| :--- | :--- |
| RFU - 002 - Tela Inicial| O sistema deverá possuir uma tela inicial com:<br>1) Menu login destinado à autenticação e acesso dos funcionários cadastrados no sistema.|
|RN01|Armazenamento de Sessão Local - Como o software executa localmente, a sessão deve expirar após 20 minutos de inatividade para evitar que o sistema fique aberto caso o Diretor se afaste do computador da secretaria.
|RN02|Bloqueio por Tentativas - Após 5 tentativas consecutivas de login incorreto para o mesmo usuário, o acesso local deve ser temporariamente bloqueado por 5 minutos para evitar ataques de força bruta.

### 3.3. Telas

![login.png](imagens/login.png)

### 3.4. Descrição dos campos

obs: incluir modelagem de dados 

## 4. Modelo de dados

obs: incluir diagrama de md do bd

### 4.1. Outros diagramas

obs: incluir diagramas caso de uso e sequencia

## 6. Revisões e aprovações do documento
| Autor | Turma | Data | Descrição |
| :--- | :--- | :--- | :--- |
| Fabiana Santos | Tec Info 2026 | 29/05/2026 | Elaboração da HU. |

| Revisor | Órgão | Data | Descrição |
| :--- | :--- | :--- | :--- |
| Fabiana Santos | Tec Info 2026 | 11/06/2026 | Complementação do caso da HU. |
| | | | |

| Aprovador | Órgão | Aprovado | Observações |
| :--- | :--- | :--- | :--- |
| | | | |