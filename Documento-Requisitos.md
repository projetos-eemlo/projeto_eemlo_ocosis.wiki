# OCOSIS - 2026
## Documento de Requisitos do Sistema

**Sistema:** OCOSIS  
**Versão:** 0.1  

### Histórico de Alterações

| Data | Versão | Descrição | Autor |
| :---: | :---: | :--- | :--- |
| 06/05/2026 | 0.0 | Criação do documento de requisitos, identificação dos requisitos, descrição dos requisitos funcionais. | Yuri, Vitor, Carlos, Patricia, Brayan |
| | | | |

---

## 1. Introdução

### 1.1 Visão geral do documento
Além desta seção introdutória, as seções seguintes estão organizadas como descrito abaixo:
* **Seção 2 - Descrição geral do sistema:** apresenta uma visão geral do sistema, caracterizando qual é o seu escopo e descrevendo seus usuários.
* **Seção 3 - Requisitos funcionais (casos de uso):** especifica brevemente os casos de uso do sistema.
* **Seção 4 - Requisitos não funcionais:** cita e explica os requisitos não funcionais do sistema.
* **Seção 5 - Arquitetura do sistema:** apresenta uma visão geral de alto nível da arquitetura prevista no sistema, mostrando a distribuição das funções nos módulos do sistema.
* **Seção 6 - Especificação de requisitos do sistema:** descreve requisitos funcionais e não funcionais mais detalhadamente. No caso de requisitos funcionais, descreve os fluxos de eventos, prioridades, atores, entradas e saídas de cada caso de uso a ser implementado.
* **Seção 7 - Modelos do sistema:** estabelece modelos, mostrando os relacionamentos entre os componentes e o sistema e seu ambiente.
* **Seção 8 - Evolução do sistema:** apresenta mudanças e melhorias de sistema previstas.
* **Seção 9 - Glossário:** Apresenta definições de termos técnicos e relevantes.

### 1.2 Convenções, termos e abreviações
A correta interpretação deste documento exige o conhecimento de algumas convenções e termos específicos, que são descritos a seguir.

### 1.3 Identificação dos requisitos
Por convenção, a referência a requisitos é feita através do nome da subseção onde eles estão descritos seguidos do identificador do requisito, de acordo com a especificação a seguir: `[nome da subseção. identificador do requisito]`

* *Exemplo 1:* O requisito funcional `[Registro de Ocorrência.RF03]` deve estar descrito na seção de requisitos funcionais, em um bloco identificado pelo código `[RF03]`.
* *Exemplo 2:* O requisito não funcional `[Rastreabilidade de Dados.RNF02]` deve estar descrito na seção de requisitos não funcionais, especificamente no bloco identificado por `[RNF02]`.

Os requisitos devem ser identificados com um identificador único. A numeração inicia com o identificador `[RF001]` ou `[NF001]` e prossegue sendo incrementada à medida que forem surgindo novos requisitos.

### 1.4 Propriedades dos requisitos
Para estabelecer a prioridade dos requisitos, foram adotadas as denominações **“essencial”**, **“importante”** e **“desejável”**:

* **Essencial:** Requisito sem o qual o sistema não entra em funcionamento. São imprescindíveis e têm que ser implementados impreterivelmente.
* **Importante:** Requisito sem o qual o sistema entra em funcionamento, mas de forma não satisfatória. Devem ser implementados, mas o sistema poderá ser implantado e usado mesmo sem eles.
* **Desejável:** Requisito que não compromete as funcionalidades básicas do sistema. Podem ser deixados para versões posteriores do sistema caso não haja tempo hábil.

---

## 2. Descrição Geral do Sistema

### 2.1 Escopo do Sistema
O sistema Ocossis é estritamente voltado para o registro e controle de ocorrências disciplinares internas. Ele permite o cadastro de alunos, funcionários, tipos de infração e o detalhamento temporal e textual do evento. Nesta primeira versão, o sistema **não** faz envio automático de e-mails para os pais, **não** possui integração com sistemas do MEC/Simade do estado, e **não** possui aplicativo nativo (apenas versão web).

### 2.2 Usuários do Sistema (Atores)

| Ator | Descrição | Permissão |
| :---: | :--- | :--- |
| Professor | Registra fatos em sala. | Baixa |
| Direção | Gere turmas e usuários. | Total |

---

## 3. Requisitos Funcionais (RF)

### `[RF001]` Autenticação
* **Prioridade:** [x] Essencial | [ ] Importante | [ ] Desejável
* **Descrição:** O sistema deve permitir que o usuário autentique-se via e-mail e senha.
* **Critérios de Aceitação:**
  * O sistema será de acesso restrito de acordo com o perfil.
  * O sistema deve permitir logout seguro.
* **[RF06] Cadastro de Professores:** O sistema deve possuir uma tela para cadastrar os professores da instituição. A interface deve exigir os campos: `Nome Completo`, `E-mail`, `Senha` e `Disciplina Associada`.
* **[RF07] Cadastro de Disciplinas:** O sistema deve possuir uma tela para cadastrar as matérias da grade curricular. A interface deve exigir o `Nome da Disciplina` (ex: Matemática, História).

### `[RF002]` Cadastro do usuário
* **Prioridade:** [x] Essencial | [ ] Importante | [ ] Desejável
* **Descrição:** O sistema deve permitir que os usuários solicitem acesso.
* **Critério de Aceitação:** O cadastro deve ficar ativo até que o diretor aprove. Logo em seguida, deve aparecer uma mensagem de sucesso.

### `[RF003]` Criação de ocorrências
* **Prioridade:** [ ] Essencial | [x] Importante | [ ] Desejável
* **Descrição:** O sistema deve permitir a criação de ocorrências sobre os alunos, utilizando seus dados cadastrais e permitindo a seleção das infrações baseadas no modelo físico de ocorrências.
* **Critério de Aceitação:** Precisa ter os dados completos dos alunos, permitindo escolher datas retroativas e bloqueando datas futuras.

### `[RF004]` Pesquisa e gestão de turma
* **Prioridade:** [x] Essencial | [ ] Importante | [ ] Desejável
* **Descrição:** Permitir que usuários como a direção ou supervisão consigam gerenciar e consultar ocorrências de forma organizada e filtrada.
* **Critério de Aceitação:** O sistema deve filtrar corretamente ao selecionar uma turma e definir os intervalos de datas das ocorrências.

### `[RF005]` Visualizar perfil e histórico
* **Prioridade:** [x] Essencial | [ ] Importante | [ ] Desejável
* **Descrição:** O painel do sistema deve permitir exibir as ocorrências consolidadas de um aluno específico.
* **Critério de Aceitação:** O sistema deve permitir que se visualize todos os dados de ocorrência gerados ao longo do ano corrente.

---

## 4. Requisitos Não Funcionais (RNF)

### `[RNF001]` Segurança de Dados
* **Prioridade:** [ ] Essencial | [ ] Importante | [ ] Desejável
* **Descrição:** O sistema deve criptografar senhas e garantir conexões seguras.
* **Critérios de Aceitação:**
  * As senhas devem ser criptografadas utilizando algoritmos de hashing fortes (como BCrypt, Argon2 ou SHA-256 com salt).
  * O certificado SSL/TLS deve ser válido e emitido por uma autoridade certificadora confiável.

### `[RNF002]` Simade obrigatório ao salvar
* **Prioridade:** [x] Essencial | [ ] Importante | [ ] Desejável
* **Descrição:** O Nº do Simade é a chave primária do aluno e seu preenchimento deve ser obrigatório no salvamento do registro.
* **Critério de Aceitação:** Não é permitido salvar um aluno no banco de dados sem o Nº do Simade.

### `[RNF003]` Usabilidade
* **Prioridade:** [ ] Essencial | [x] Importante | [ ] Desejável
* **Descrição:** O sistema deve possuir interface responsiva e intuitiva.
* **Critério de Aceitação:** As telas devem se adaptar corretamente a dispositivos móveis (celulares e tablets), permitindo que professores registrem ocorrências facilmente fora da sala dos professores.

### `[RNF004]` Hospedagem
* **Prioridade:** [x] Essencial | [ ] Importante | [ ] Desejável
* **Descrição:** O sistema e o banco de dados devem estar disponíveis na nuvem com alta disponibilidade.
* **Critério de Aceitação:** O código frontend/backend deve estar alocado em um servidor web (como Apache/Nginx via provedores como Hostinger, AWS ou similares) e o banco de dados MySQL deve estar acessível remotamente pela aplicação com latência aceitável.

---

## 5. Especificação de Requisitos (Detalhamento)

### `[RS001]` - Autenticação no Sistema
* **Atores:** Diretor, Vice-diretor
* **Entradas:** Login (e-mail) e senha
* **Fluxo Principal:**
  1. O ator acessa a tela de Acesso ao Sistema.
  2. O ator preenche seus dados de login.
  3. O sistema valida as credenciais contra o banco SQL, concede o acesso e emite a confirmação de sucesso.
* **Exceções:**
  * Se os dados estiverem incorretos, o sistema emite uma mensagem de erro e barra o acesso.
  * Se o banco estiver fora do ar, exibe uma tela informativa de erro de conexão.

### `[RS002]` - Cadastro de Funcionários / Solicitação de Acesso
* **Atores:** Diretor, Vice-diretor
* **Entradas:** Nome completo, cargo/permissão desejada e dados de acesso.
* **Descrição:** Caso o usuário não tenha uma conta, ele poderá clicar em um botão de cadastro de funcionário. Na tela de cadastro constará o nome completo e opções de cargo/permissão para marcar:
  * **Direção:** Acesso total ao site.
  * **Supervisão:** Acesso total ao site.
  * **Professores:** Permissão exclusiva de inserção de novos registros.
* **Fluxo Principal:**
  1. O ator preenche o formulário de cadastro.
  2. O sistema armazena os dados no banco SQL com status "Pendente" até a aprovação da direção.
* **Exceções:**
  * Se os dados forem inválidos ou houver falha de banco, uma tela de erro estruturada aparecerá para o usuário.

### `[RS003]` - Registro de Nova Ocorrência
* **Atores:** Diretor ou Vice-diretor (e professores conforme nível de acesso)
* **Entradas:** Nome completo do aluno, número do Simade, data de nascimento (preenchidos automaticamente ao selecionar o aluno pela busca), infrações cometidas (com possibilidade de elementos variáveis), detalhamento do ocorrido, data e hora da ocorrência (bloqueando períodos futuros), turma do aluno, matéria lecionada e o professor responsável pelo horário.
* **Fluxo Principal:**
  1. O ator acessa a tela de listagem de alunos.
  2. O ator seleciona o aluno por meio do campo de pesquisa.
  3. O ator confirma se deseja registrar uma nova ocorrência ou consultar o histórico.
  4. Ao selecionar "Registrar ocorrência", o sistema redireciona para a página correspondente e emite a confirmação ao salvar os dados.
* **Exceções:** * O aluno pode não possuir histórico prévio se nenhuma ocorrência tiver sido gerada anteriormente.

### `[RS004]` - Pesquisa e Gestão de Turmas
* **Atores:** Diretor, Vice-diretor
* **Entradas:** Filtro por turma, intervalo de datas e tipos de infrações.
* **Fluxo Principal:**
  1. O ator acessa a tela de pesquisa e gestão de turmas.
  2. Define os filtros de pesquisa desejados (principalmente a Turma).
  3. Seleciona um aluno específico na listagem exibida para análise minuciosa.
* **Exceções:**
  * Se os filtros resultarem em dados inválidos ou inconsistentes, o sistema exibe um aviso em tela.

### `[RS005]` - Perfil e Histórico do Aluno
* **Atores:** Diretor, Vice-diretor
* **Entradas:** Nome do aluno (buscado a partir da tela de pesquisa/gestão de turma).
* **Fluxo Principal:**
  1. O ator localiza e seleciona o aluno na listagem da turma.
  2. O sistema redireciona o ator para a tela de Perfil e Histórico.
  3. O sistema consulta o banco SQL e renderiza todo o histórico de ocorrências registradas no ano.

---

## 6. Arquitetura de Dados / Modelagem de Dados
* **6.1 Tabelas:** O banco Relacional (MySQL) é estruturado em quatro entidades principais: `alunos` (dados e identificador Simade), `funcionarios` (credenciais e cargo), `tiposinfracao` (catálogo padronizado) e `ocorrencias` (tabela transacional unindo as chaves estrangeiras com data, horário e descrição).
* **6.2 Modelagem:** *(Insira ou referencie aqui o Diagrama de Entidade-Relacionamento (DER))*

---

## 7. Telas do Sistema
*(Insira aqui os mockups ou wireframes das telas do sistema)*

---

## 8. Evolução do Sistema
Planejamento para o futuro deste software (Ex: Geração de relatórios consolidados em formato PDF, integração automatizada com sistemas governamentais estaduais/federais).

---

## 9. Glossário Técnico
*Definição de termos e acrônimos para facilitar o entendimento de novos desenvolvedores ou stakeholders:*
* **Simade:** Sistema Integrado de Gestão da Administração Escolar.
* **SQL:** Structured Query Language (Linguagem de Consulta Estruturada utilizada para manipulação de bancos de dados relacionais).