# [HU‐05 ‐ Manter Ocorrencia]

* Escola Estadual Maria de Lourde Oliveira
* Projeto: OCOSIS (Sistema de Ocorrencias)
* Cliente: Direção
* Documento: História de usuário
* Título: HU-05 - Manter Ocorrencia
* Autor(a): Fabiana Santos
* Data: Belo Horizonte, 16/06/2026.

## 1. Descrição

História de usuário (HU) que permite ao administrador cadastrar ocorrencias e vinculá-las a um aluno.


## 2. História de usuário

- **Eu** Diretor
- **Quero** cadastrar ocorrências
- **Para** manter um histórico de ocorrências dos alnos

### 2.1. Atores

Diretor

### 2.2. Formas de acesso

O software funcionará localmente.

## 3. Critérios de aceitação, regras, validação e definições de tela

### 3.1. Critérios de aceitação
| Critério | Descrição |
| :--- | :--- |
| **CA01** | **Registro com Sucesso** - Dado que preencho corretamente os campos obrigatórios em "Dados do Aluno" e "Detalhes da Ocorrência", quando clico no botão "Salvar Ocorrência", então o sistema deve registrar a ocorrência vinculada ao aluno e exibir uma mensagem de sucesso. |
| **CA02** | **Adição de Infração Personalizada** - Dado que o motivo da ocorrência não está nas opções padrão, quando digito o texto no campo "Outro tipo de infração..." e clico em "Adicionar à Lista", então o sistema deve incluir e selecionar essa nova infração para o registro atual. |
| **CA03** | **Seleção Múltipla de Infrações** - Dado que o aluno cometeu mais de uma infração, quando seleciono duas ou mais opções (ex: "Atraso" e "Desrespeito"), então o sistema deve vincular todas as opções marcadas à mesma ocorrência. |
| **CA04** | **Validação de Campos Vazios** - Dado que o formulário possui campos em branco, quando tento clicar em "Salvar Ocorrência", então o sistema deve destacar os campos obrigatórios não preenchidos (como Nome Completo e Descrição Detalhada) e bloquear a ação. |

---

### 3.2. Regras de negócio e validação

| Regra | Descrição |
| :--- | :--- |
| **RN01** | **Data da Ocorrência** - Conforme a interface ("Permite retroativa"), o campo "Data" deve aceitar datas iguais ou anteriores à data de hoje, mas deve bloquear estritamente a inserção de datas futuras. |
| **RN02** | **Condicionalidade de Contexto (Sala de Aula)** - Os campos "Matéria" e "Professor(a) do Horário" não devem ser de preenchimento obrigatório, assumindo que a ocorrência pode ter acontecido fora do ambiente de sala (ex: pátio, intervalo). |
| **RN03** | **Obrigatoriedade de Tipo de Infração** - O sistema deve exigir que pelo menos 1 (um) "Tipo de Infração" esteja selecionado (seja das opções pré-definidas ou adicionado na lista personalizada) para permitir o salvamento. |
| **RN04** | **Formato do SIMADE** - O campo "Nº SIMADE" deve validar se a entrada corresponde ao padrão numérico oficial de registro do aluno, não aceitando caracteres especiais ou letras. |
| **RN05** | **Busca/Preenchimento de Aluno** - Ao preencher o "Nº SIMADE" ou o "Nome Completo", idealmente o sistema deve validar se o aluno existe na base de dados para evitar registros órfãos ou nomes digitados com erro ortográfico. |



### 3.3. Telas
ALTERAR TELA 

![HU0X_OCORRENCIA.png](imagens/HU0X_OCORRENCIA.png)

### 3.4. Descrição dos campos

## 4. Modelo de dados

### 4.1. Outros diagramas

## 6. Revisões e aprovações do documento