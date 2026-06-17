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

*Eu* diretor

*Quero* acessar o sistema

*Para* cadastrar ocorrencias relacionadas alunos

### 2.1. Atores
Diretor/ Vice-diretor

### 2.2. Formas de acesso

O software executará localmente.

## 3. Critérios de aceitação, regras, validação e definições de tela

### 3.1. Critérios de aceitação
| Critério | Descrição |
| :--- | :--- |
| **CA01** | **Cadastro de Turma com Dados Válidos** - Dado que sou um administrador logado, quando preencho o formulário de nova turma com nome, ano letivo, turno e capacidade máxima, e clico em "Salvar", então o sistema deve registrar a turma e exibir uma mensagem de sucesso. |
| **CA02** | **Validação de Campos Obrigatórios** - Dado que estou na tela de cadastro de turma, quando tento salvar sem preencher os campos obrigatórios, então o sistema deve exibir mensagens de erro e impedir o processamento. |
| **CA03** | **Prevenção de Duplicidade** - Dado que tento cadastrar uma turma com um nome que já existe para o mesmo ano letivo, quando clico em "Salvar", então o sistema deve impedir a criação e informar que a turma já está cadastrada. |
| **CA04** | **Edição de Informações** - Dado que existe uma turma cadastrada, quando altero as informações permitidas e clico em "Atualizar", então o sistema deve persistir as novas alterações e atualizar a listagem. |
| **CA05** | **Bloqueio de Exclusão com Vínculo** - Dado que uma turma possui alunos matriculados, quando tento deletar esta turma, então o sistema deve impedir a exclusão e exibir um alerta informando que não é possível remover turmas com alunos ativos. |
| **CA06** | **Filtros na Listagem** - Dado que estou na tela de consulta de turmas, quando aplico o filtro por "Ano Letivo" ou "Turno", então o sistema deve exibir apenas os registros que correspondam aos critérios selecionados. |

### 3.2. Regras de negócio e validação
| Regra | Descrição |
| :--- | :--- |
| **RN01** | **Limite de Capacidade** - O sistema deve validar se o número de alunos matriculados em uma turma nunca ultrapassa a "Capacidade Máxima" definida no cadastro. |
| **RN02** | **Ano Letivo Único** - Uma turma deve ser vinculada obrigatoriamente a um ano letivo. O sistema não deve permitir que a mesma turma exista em dois anos diferentes sem o respectivo cadastro de ano. |
| **RN03** | **Dependência de Professores/Disciplinas** - A exclusão de um registro de turma só será permitida se não houver vínculos ativos com professores ou grades de horários. |
| **RN04** | **Formato do Código da Turma** - O código da turma deve seguir um padrão alfanumérico definido pelo sistema (ex: ANO-TURMA-TURNO), impedindo duplicidade global. |
| **RN05** | **Status de Turma** - As turmas devem possuir um status ("Ativa", "Encerrada", "Suspensa"). Turmas com status "Encerrada" não podem sofrer alterações ou novas matrículas. |

### 3.3. Telas

incluir telas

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