**Nome do Documento:** Especificação de Requisitos de Software - SIGESI
**Versão:** 1.0
**Data:** 16/10/2025
**Autores:** Antonio Marcos, Ézio Alves, Joel Júnior

# Introdução

## Propósito do Documento

O propósito deste documento é detalhar a totalidade dos Requisitos Funcionais e Não-Funcionais para o Sistema de Gerenciamento da SEINFRA (SIGESI). Ele servirá como a fonte única da verdade para as equipes de desenvolvimento, teste e validação, garantindo que o produto final atenda precisely aos objetivos de negócio e às necessidades dos usuários.

## Escopo do Produto

O SIGESI é uma plataforma web centralizada projetada para digitalizar e otimizar o fluxo de trabalho da SEINFRA. O escopo do produto abrange três módulos principais:

* **Portal do Cidadão:** Uma interface pública para que os cidadãos possam submeter e acompanhar suas solicitações de serviço.

* **Sistema de Gerenciamento Central:** A interface principal para *Operadores* e *Administradores*, permitindo a gestão completa de documentos, a formalização de protocolos e a criação e atribuição de demandas de campo.

* **Ferramenta de Campo:** Uma interface móvel simplificada para que os *Agentes de Campo* recebam, atualizem e concluam as demandas que lhes foram atribuídas.

Estão explicitamente ***fora do escopo*** deste projeto: funcionalidades de Recursos Humanos (como gestão de ponto), integrações com outros sistemas legados da prefeitura e suporte técnico contínuo após a entrega acadêmica do projeto.

## Definições, Acrônimos e Abreviações

* **SIGESI:** Sistema de Gerenciamento da SEINFRA.

* **SEINFRA:** Secretaria de Infraestrutura.

* **Solicitação:** O registro inicial de um pedido ou problema, feito por um *Cidadão* através do portal.

* **Protocolo:** A formalização de uma *Solicitação* dentro do sistema, realizada por um *Operador*. É o registro oficial interno.

* **Demanda:** Uma tarefa acionável gerada a partir de um *Protocolo*, contendo as instruções para a execução de um serviço por um *Agente de Campo*.

* **DER:** Diagrama de Entidade-Relacionamento.

* **EAP:** Estrutura Analítica do Projeto.

# Visão Geral do Produto

## Resumo da Visão do Sistema

O SIGESI foi concebido para resolver a ineficiência crônica e a falta de transparência causadas pelo atual sistema de gestão da SEINFRA, que é manual e baseado em papel. A visão do produto é ser uma plataforma digital sob medida que centraliza a gestão de documentos e o fluxo de demandas, proporcionando organização, agilidade, controle e a capacidade de gerar dados para análise gerencial, melhorando tanto a operação interna quanto a percepção pública da secretaria.

## Perfis de Usuário

* **Cidadão (Solicitante):** Usuário externo do sistema que interage através do portal web. Busca praticidade para registrar solicitações e transparência para acompanhar seu andamento.

* **Operador:** Usuário interno que utiliza o Sistema de Gerenciamento Central. É responsável pela triagem de solicitações, formalização de protocolos e criação e gestão de demandas. Busca controle, organização e eficiência.

* **Administrador:** Um *Operador* com privilégios elevados. Além de todas as funções do Operador, é responsável pela gestão de usuários e permissões no sistema.

* **Agente de Campo:** Usuário interno que interage com o sistema através de uma interface móvel. É responsável por receber e executar as *DemandAS*. Busca clareza nas tarefas e simplicidade para reportar o progresso.

# Requisitos Funcionais

## Épico 1: Gestão de Solicitações pelo Cidadão

Este épico descreve as funcionalidades disponíveis para o usuário *Cidadão* (*Solicitante*) no portal público do SIGESI.

### US-01: Autenticação com Conta Google

**História de Usuário:** *"Como um cidadão, eu quero me autenticar no portal usando minha conta Google, para que eu possa acessar minha área pessoal de forma rápida e segura."*

**Critérios de Aceitação:**

1. A página de login deve apresentar "Entrar com Google" como o único método de autenticação.

2. Ao acionar a autenticação, o usuário deve ser redirecionado para o fluxo de autorização padrão do Google (OAuth).

3. Após a autenticação bem-sucedida, o sistema deve capturar o *Nome* e o *Email* do usuário a partir do seu perfil Google.

4. Se for o primeiro acesso do usuário, um perfil deve ser criado no banco de dados do SIGESI associado ao seu email.

5. O usuário deve ser redirecionado para o seu "Dashboard Pessoal" imediatamente após o login.

### US-02: Criação de Nova Solicitação

**História de Usuário:** *"Como um cidadão, eu quero preencher e submeter um formulário com os detalhes da minha solicitação, para que a SEINFRA tenha as informações necessárias para o atendimento."*

**Critérios de Aceitação:**

1. O formulário de nova solicitação deve conter os seguintes campos:

   * **Tipo de Solicitação** (Menu Suspenso) - *Obrigatório*

   * **Assunto** (Campo de Texto Curto) - *Obrigatório*

   * **Descrição do Problema** (Área de Texto Longo) - *Obrigatório*

   * **Endereço da Ocorrência** (Campo de Texto) - *Obrigatório*

   * **Anexar Fotos e Documentos** (Upload de Arquivos) - *Opcional*

2. O sistema deve permitir o upload de múltiplos arquivos, contanto que o tamanho total por submissão não exceda *5MB*.

3. O botão de submissão do formulário deve permanecer desabilitado até que todos os campos obrigatórios sejam preenchidos.

4. Ao submeter com sucesso, o sistema deve exibir uma mensagem de confirmação contendo um *número de protocolo* único para a solicitação.

### US-03: Visualização do Histórico de Solicitações

**História de Usuário:** *"Como um cidadão, eu quero visualizar uma lista de todas as minhas solicitações no meu dashboard pessoal, para que eu possa acompanhar seu progresso de forma simples e direta."*

**Critérios de Aceitação:**

1. O dashboard pessoal deve exibir uma lista ou tabela contendo o histórico de solicitações do usuário.

2. A lista deve exibir as seguintes informações para cada solicitação: *Número do Protocolo*, *Assunto*, *Data de Abertura*, *Descrição (resumida)* e *Status*.

3. Por padrão, a lista deve ser ordenada da solicitação mais recente para a mais antiga.

4. Não haverá uma tela de detalhes separada; todas as informações relevantes para o cidadão estarão presentes nesta visualização em lista.

## Épico 2: Triagem e Gestão de Demandas pelo Operador

Este épico detalha o fluxo de trabalho do usuário *Operador* dentro do Sistema de Gerenciamento Central, desde o recebimento de uma nova solicitação até o encerramento da demanda de campo correspondente.

### US-04: Triagem de Novas Solicitações

**História de Usuário:** *"Como um Operador, eu quero visualizar todas as novas solicitações de cidadãos em uma 'caixa de entrada' centralizada, para que eu possa iniciar o processo de formalização."*

**Critérios de Aceitação:**

1. O sistema deve possuir uma tela de "Caixa de Entrada" ou "Novas Solicitações" que lista todas as solicitações de cidadãos que ainda não foram processadas.

2. A lista de triagem deve exibir, no mínimo, as seguintes informações para cada solicitação: *Assunto*, *Endereço da Ocorrência*, *Tipo de Solicitação* e *Data de Abertura*.

3. Cada solicitação na lista deve ter uma ação primária, como "Processar" ou "Aceitar", que remove o item da caixa de entrada e inicia o próximo passo do fluxo.

### US-05: Formalização da Solicitação em Protocolo

**História de Usuário:** *"Como um Operador, após aceitar uma solicitação, eu quero convertê-la em um Protocolo formal, para que ela seja registrada e rastreada oficialmente no sistema."*

**Critérios de Aceitação:**

1. A ação de "Aceitar" uma solicitação deve levar o Operador a uma tela de criação de *Protocolo*.

2. O formulário de criação de *Protocolo* deve vir pré-preenchido com todas as informações herdadas da *Solicitação* original (descrição, anexos, etc.).

3. O Operador deve confirmar manually a criação do *Protocolo*. O sistema não deve executar esta ação de forma automática.

### US-06: Geração e Atribuição de Demanda de Campo

**História de Usuário:** *"Como um Operador, eu quero gerar uma Demanda a partir de um Protocolo e atribuí-la a um Agente de Campo, para que a tarefa seja executada."*

**Critérios de Aceitação:**

1. A partir da visualização de um *Protocolo*, deve haver uma opção clara para "Gerar Demanda".

2. Esta ação deve abrir um formulário de criação de *Demanda*, pré-preenchido com os dados relevantes do *Protocolo*.

3. O formulário de *Demanda* deve conter campos para informações internas, não visíveis ao cidadão, como "Notas do Operador" ou "Nível de Prioridade".

4. O formulário deve incluir um campo para selecionar o *Agente* responsável a partir de uma lista de todos os agentes cadastrados. A carga de trabalho do agente não é exibida nesta tela.

5. A criação e atribuição da *Demanda* devem ser confirmadas manualmente pelo Operador.

### US-07: Acompanhamento e Encerramento de Demandas

**História de Usuário:** *"Como um Operador, eu quero monitorar o progresso das demandas em andamento, interagir com os Agentes e confirmar o encerramento do trabalho."*

**Critérios de Aceitação:**

1. O Operador pode monitorar as demandas em andamento através do *Dashboard* e de uma tela de "Visualização de Documentos" com ferramentas de busca e filtro.

2. O Operador pode adicionar comentários a uma *Demanda* em andamento, que serão visíveis ao *Agente* atribuído.

3. Quando um *Agente* altera o status de uma *Demanda* para "Concluída", ela deve ser movida para uma fila ou estado de "Aguardando Encerramento" na visão do Operador.

4. O Operador deve ter uma ação final de "Fechar Demanda" para formalmente encerrar o processo. Apenas esta ação do Operador move a *Demanda* para o estado final "Fechada".

## Épico 3: Execução de Demandas pelo Agente de Campo

Este épico define as funcionalidades da interface móvel do *Agente*, focada em simplicidade e eficiência para o trabalho em campo.

### US-08: Acesso à Lista de Tarefas

**História de Usuário:** *"Como um Agente de Campo, ao acessar a aplicação, eu quero ver imediatamente uma lista de todas as minhas demandas ativas, para que eu possa planejar e executar meu trabalho."*

**Critérios de Aceitação:**

1. A tela inicial da aplicação, após o login, deve ser a lista de demandas atribuídas ao Agente.

2. Cada item na lista deve exibir as informações essenciais para identificação rápida: *Tipo de Solicitação*, *Assunto*, *Endereço* e um resumo da *Descrição*.

3. A interface deve prover uma funcionalidade de *filtro* para que o Agente possa organizar sua lista de tarefas.

### US-09: Detalhamento e Atualização de Demanda

**História de Usuário:** *"Como um Agente de Campo, eu quero acessar todos os detalhes de uma demanda e registrar meu progresso com comentários e fotos, para que o Operador tenha visibilidade total do meu trabalho."*

**Critérios de Aceitação:**

1. Ao selecionar uma demanda, o sistema deve exibir uma tela de detalhes com acesso a todas as informações da demanda, incluindo anexos originais.

2. A interface deve permitir que o Agente adicione comentários de texto de forma simples e anexe fotos a esses comentários.

3. O Agente pode alterar o status de uma demanda. Os status que o Agente pode selecionar são: *Em Andamento*, *Pendente de Material* e *Concluída*.

### US-10: Conclusão de uma Demanda

**História de Usuário:** *"Como um Agente de Campo, eu quero marcar uma demanda como 'Concluída' para sinalizar ao Operador que o trabalho foi finalizado da minha parte."*

**Critérios de Aceitação:**

1. A mudança de status para *Concluída* não exige um comentário final obrigatório.

2. Após ser marcada como *Concluída*, a demanda permanece na lista de tarefas do Agente (possivelmente com um indicador visual de "Aguardando Encerramento") até que o *Operador* execute a ação final de "Fechar Demanda" no sistema central.

# Requisitos Não-Funcionais

Esta seção define os padrões de qualidade, operação e tecnologia que o sistema SIGESI deve atender.

## Segurança

* **RNF-01: Controle de Acesso Baseado em Papéis (RBAC):** O sistema deve implementar um controle de acesso estrito baseado nos papéis dos usuários. As funcionalidades disponíveis para um *Operador* devem ser um subconjunto das disponíveis para um *Administrador*, que terá acesso exclusivo às telas de gerenciamento de usuários.

* **RNF-02: Logs de Auditoria:** O sistema deve manter um registro de auditoria (log) de todas as ações consideradas críticas. Isso inclui, mas não se limita a: criação e exclusão de usuários, alteração de permissões, e exclusão de documentos ou demandas.

## Desempenho

* **RNF-03: Tempo de Carregamento de Tela:** Nenhuma tela principal do sistema (dashboard, listas, formulários) deve levar mais de *3 segundos* para ser carregada e se tornar interativa em uma conexão de internet banda larga padrão (10 Mbps).

* **RNF-04: Carga de Usuários Simultâneos:** A arquitetura do sistema deve ser projetada para suportar até *50* *Operadores* utilizando as funcionalidades do sistema de gerenciamento central simultaneamente, sem degradação perceptível da performance.

## Usabilidade

* **RNF-05: Compatibilidade de Navegador:** O sistema, em suas interfaces web (Portal do Cidadão e Sistema Central), garante compatibilidade funcional e visual apenas com as duas versões estáveis mais recentes do navegador *Google Chrome*.

* **RNF-06: Interface Móvel (Mobile-First):** A interface do *Agente* de Campo deve ser projetada com uma abordagem "Mobile-First". Todos os componentes, textos e áreas de interação devem ser otimizados para garantir a legibilidade e a facilidade de uso em telas pequenas e sensíveis ao toque de smartphones.