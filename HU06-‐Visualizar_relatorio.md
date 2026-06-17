# [HU-05 - Visualização e Impressão de Relatórios]

* Escola Estadual Maria de Lourde Oliveira
* Projeto: OCOSIS (Sistema de Ocorrencias)
* Cliente: Direção
* Documento: História de usuário
* Título: HU-05 - Visualização e Impressão de Relatórios
* Autor(a): Pietro Soares Rios / Equipe
* Data: Belo Horizonte, 11/06/2026.

## 1. Descrição
Esta história de usuário descreve a funcionalidade de acesso ao perfil do aluno para visualização do histórico de ocorrências (linha do tempo), incluindo a capacidade de editar, salvar e emitir (imprimir) o relatório completo, garantindo que o acesso e a impressão sejam restritos apenas aos perfis autorizados.

## 2. História de usuário

- **Eu** diretor / vice-diretor
- **Quero** acessar o relatório do aluno
- **Para** visualizar, editar, salvar e imprimir as ocorrências registradas.

### 2.1. Atores
- Diretor / Vice-diretor (Acesso total: visualização, edição, salvar e imprimir)
- Professor (Acesso restrito: apenas visualização de turmas vinculadas, sem permissão de impressão)

### 2.2. Formas de acesso
O software executará localmente no navegador. O acesso se dá através do menu de navegação na aba "4. Perfil do Aluno", após pesquisa na tela de listagem de turmas.

## 3. Critérios de aceitação, regras, validação e definições de tela

### 3.1. Critérios de aceitação

* **CA01 - Acesso à Visualização:** Dado que sou um usuário com permissão adequada, Quando pesquiso por um aluno e clico em seu perfil, Então o sistema deve carregar a tela "Perfil e Histórico" contendo os dados do aluno e a Linha do Tempo de ocorrências.
* **CA02 - Restrição de Visualização:** Dado que um usuário com perfil não autorizado (ex: Aluno ou funcionário sem vínculo) tenta acessar a URL do relatório, Quando a requisição for submetida, Então o sistema deve bloquear a visualização e exibir um aviso de "Acesso restrito".
* **CA03 - Permissão de Impressão:** Dado que sou um usuário da Direção ou Supervisão, Quando visualizo o relatório do aluno, Então o botão "Imprimir Relatório" deve estar visível e funcional.
* **CA04 - Restrição de Impressão:** Dado que sou um usuário com perfil de Professor, Quando visualizo o relatório do aluno, Então o botão "Imprimir Relatório" não deve ser exibido (ou deve estar desabilitado).

### 3.2. Regras de negócio e validação

* **RN01 - Resumo Automático:** O bloco "Resumo do Ano Letivo" deve calcular automaticamente o total de registros gerados no ano corrente e identificar a infração com maior número de reincidências.

### 3.3. Telas
Protótipo de referência: ![HU0X_EMITIR_RELATORIO_OCORRENCIA.png](imagens/HU0X_EMITIR_RELATORIO_OCORRENCIA.png) (Interface "4. Perfil e Histórico").

### 3.4. Descrição dos campos
* **Dados Cadastrais (Somente leitura):**
  * Nome completo do Aluno no cabeçalho
  * Nº SIMADE
  * Data de Nascimento
  * Turma Atual
* **Resumo do Ano Letivo (Gerado pelo sistema):**
  * Total de Ocorrências (quantidade)
  * Infração mais reincidente (texto descritivo)
* **Tabela Linha do Tempo de Ocorrências:**
  * Data
  * Horário
  * Matéria/Professor responsável pelo registro
  * Tipo(s) de infração
  * Relato (Botão de ação: "Ler Relato Completo")
* **Ações Globais da Tela:**
  * Botão "Imprimir Relatório" (condicional por permissão)
  * Botão "Editar" (condicional por permissão)

## 4. Modelo de dados
*precisa de relacionamento entre as tabelas de `Usuarios` (pra verificar cargo/permissão de impressão), `Alunos` (pra puxar SIMADE, Turma e Nascimento) e `Ocorrencias` (para listar o histórico).*

### 4.1. Outros diagramas
(Inserir diagramas de caso de uso e sequência posteriormente)

## 6. Revisões e aprovações do documento

| Autor | Turma | Data | Descrição |
| :--- | :--- | :--- | :--- |
| Pietro Soares | Tec Info 2026 | 11/06/2026 | Elaboração da HU de Visualização e Impressão de Relatórios. |