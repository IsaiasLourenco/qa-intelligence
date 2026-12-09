# Princípios de UX/UI — Workspaces e temas

## 1. Objetivo

Registrar princípios e decisões de experiência e interface para os workspaces do QA Intelligence, incluindo uso pessoal ou empresarial, aparência clara ou escura e facilidade de evolução do produto.

Este documento orienta o desenho do produto. Não substitui os critérios de aceitação funcionais nem autoriza a implementação de decisões marcadas como **Pendente**.

## 2. Princípios de experiência

1. **Clareza:** nomes, ações e estados devem ser compreensíveis sem exigir conhecimento técnico.
2. **Consistência:** componentes e padrões de navegação devem se comportar da mesma forma nas diferentes áreas do sistema.
3. **Segurança compreensível:** a interface deve deixar claro em qual workspace a pessoa está e quais ações seu papel permite.
4. **Acessibilidade:** contraste, foco por teclado, rótulos e mensagens devem permitir o uso por pessoas com diferentes necessidades.
5. **Responsividade:** as funções principais devem continuar utilizáveis em telas menores.
6. **Evolução gradual:** decisões visuais devem permitir adicionar recursos sem reconstruir toda a interface.
7. **Sem diferenciação artificial:** a experiência pessoal e empresarial deve compartilhar os mesmos fundamentos, exceto quando uma necessidade real justificar tratamento diferente.

## 3. Workspaces pessoais e empresariais

### Princípio proposto

Um workspace representa um espaço de trabalho e de acesso. Ele pode ser usado por uma pessoa ou por uma equipe/empresa.

A distinção entre uso pessoal e empresarial não deve criar duas versões diferentes do produto no MVP. O fluxo principal, a navegação e os componentes podem ser compartilhados.

### Decisão pendente

Definir se o sistema precisa registrar explicitamente um tipo de workspace, como:

- **Pessoal**
- **Equipe ou empresa**

Uma alternativa mais simples para o MVP é não exigir esse campo e permitir que a pessoa nomeie o workspace conforme seu uso. A escolha pode ser revista quando houver funcionalidades que dependam efetivamente dessa distinção, como cobrança, administração empresarial ou políticas específicas.

### Implicações de interface

- Mostrar claramente o nome do workspace ativo.
- Permitir trocar entre workspaces dos quais a pessoa é membro.
- Não sugerir que um workspace pessoal tenha menos segurança ou menos capacidade por padrão.
- Não mostrar recursos empresariais que ainda não existam ou não estejam disponíveis para aquele usuário.
- Exibir convites e membros apenas para papéis autorizados.

## 4. Tema claro e escuro

### Proposta para o MVP

Oferecer tema claro e escuro sem duplicar telas ou componentes. A estrutura da interface permanece a mesma; mudam as cores e, quando necessário, os elementos visuais associados ao tema.

### Decisões pendentes

1. O sistema oferecerá apenas tema claro e escuro ou também uma opção “seguir o sistema”?
2. Qual será o tema inicial para uma conta nova?
3. A preferência de tema será salva por usuário ou por dispositivo?
4. A preferência será a mesma em todos os workspaces?

### Princípios visuais

- Manter contraste suficiente entre texto, fundo, bordas e estados interativos.
- Não comunicar estados apenas por cor; combinar cor com texto, ícone ou outro indicador.
- Usar tokens de design para cores e demais valores visuais, em vez de espalhar valores fixos por cada tela.
- Verificar formulários, tabelas, menus, diálogos, notificações e estados de erro nos dois temas.
- Evitar que o tema escuro seja apenas uma inversão automática de cores que prejudique legibilidade ou hierarquia.

## 5. Navegação e orientação

A interface deve ajudar a pessoa a entender onde está e o que está visualizando.

Elementos propostos:

- identificação persistente do workspace ativo;
- navegação clara entre áreas do produto;
- indicação do projeto atual, quando aplicável;
- caminho de navegação quando houver hierarquias profundas;
- confirmação visual antes de ações destrutivas;
- estados vazios que expliquem o que pode ser feito a seguir;
- mensagens de sucesso, erro e carregamento com linguagem direta.

**Pendente:** definir a organização final das áreas de navegação do produto. A estrutura deve ser validada com os fluxos reais do MVP, não antecipada com telas para funcionalidades ainda não definidas.

## 6. Papéis e ações na interface

A interface deve refletir as permissões do membro, mas não é o mecanismo de segurança.

- Ações não permitidas podem ficar ocultas ou desabilitadas, conforme a decisão de UX.
- Quando uma ação estiver indisponível, explicar o motivo quando isso ajudar a pessoa a entender o próximo passo.
- O backend deve validar cada operação protegida, mesmo que a interface não mostre o botão.
- Uma falha de autorização deve produzir uma mensagem clara, sem revelar dados de outro workspace.

Os papéis funcionais acordados são:

- `Owner` — proprietário do workspace.
- `Admin` — administrador.
- `Member` — membro.
- `Viewer` — leitor, sem permissão para alterar conteúdo.

Os detalhes das permissões permanecem definidos no documento de critérios de aceitação de workspaces e membros.

## 7. Componentes e facilidade de manutenção

Para reduzir retrabalho futuro:

- reutilizar componentes comuns para botões, campos, menus, tabelas, diálogos e notificações;
- centralizar cores e valores visuais em tokens ou variáveis de tema;
- manter os mesmos componentes funcionais nos temas claro e escuro;
- separar decisões de apresentação da lógica de autorização;
- usar textos de interface consistentes para os mesmos conceitos;
- evitar dependência de cores isoladas para indicar permissões ou estados;
- testar componentes compartilhados em telas pequenas e com navegação por teclado.

A escolha de tecnologia e a implementação desses padrões serão definidas na etapa técnica correspondente.

## 8. Acessibilidade e mensagens

Critérios de UX a considerar durante o desenho e os testes:

- controles com rótulos claros;
- foco visível durante navegação por teclado;
- sequência de foco lógica;
- contraste adequado nos dois temas;
- mensagens de validação associadas aos campos;
- erros descritos em linguagem compreensível;
- ícones acompanhados de rótulos ou alternativas acessíveis quando necessário;
- áreas clicáveis suficientemente fáceis de identificar e usar.

## 9. Escopo do MVP

### Incluído como direção de produto

- experiência compartilhada para uso pessoal e empresarial;
- identificação do workspace ativo;
- navegação compatível com múltiplos workspaces;
- suporte planejado a tema claro e escuro;
- interface coerente com os papéis de membro;
- mensagens claras para estados vazios, erros e ações importantes;
- padrões reutilizáveis para facilitar evolução.

### Fora do escopo até decisão ou necessidade comprovada

- interfaces completamente diferentes para workspace pessoal e empresarial;
- personalização visual individual por empresa;
- temas personalizados por workspace;
- dashboards ou telas para funcionalidades de produto ainda não definidas;
- regras comerciais ou de cobrança associadas ao tipo de workspace.

## 10. Decisões a confirmar

1. O workspace terá um tipo explícito — pessoal ou equipe/empresa — no MVP?
2. O tema terá as opções claro, escuro e “seguir o sistema”?
3. Como e onde será salva a preferência de tema?
4. A preferência de tema será global para a conta ou independente por workspace?
5. Qual será a estrutura de navegação do primeiro fluxo funcional do MVP?
6. Ações não autorizadas serão ocultadas, desabilitadas ou apresentadas com explicação?
7. Quais requisitos de acessibilidade serão usados como critérios formais de aceite?

## 11. Relação com outros documentos

- Os papéis e regras de acesso são detalhados em **Critérios de aceitação — Workspaces e membros**.
- O isolamento entre workspaces é registrado em **ADR-001: Isolamento de dados entre workspaces**.
- Este documento registra princípios de UX/UI e decisões visuais; não substitui esses documentos.
