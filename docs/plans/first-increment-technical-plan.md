# Plano técnico do primeiro incremento — QA Intelligence

## 1. Objetivo

Planejar a implementação do primeiro fluxo funcional do QA Intelligence: uma pessoa autenticada cria um workspace, torna-se sua proprietária e só consegue acessar workspaces dos quais seja membro.

Este plano segue o escopo do MVP e os documentos de critérios de aceitação, UX/UI e fluxos de usuário. Ele não aprova decisões que ainda estejam marcadas como pendentes.

## 2. Estado atual conhecido

- O projeto Laravel inicia localmente e exibe a página padrão.
- O arquivo `.env` está configurado para conectar ao MySQL local.
- A conexão ao banco e o estado das migrações ainda devem ser verificados antes de implementar funcionalidades.
- A configuração local e as credenciais do `.env` não devem ser registradas no Git.

## 3. Escopo do incremento

### Incluído

- Verificar que o Laravel se conecta ao banco MySQL esperado.
- Revisar as migrações existentes antes de executá-las.
- Implementar ou integrar autenticação, após verificar o que já existe no projeto.
- Permitir que uma pessoa autenticada crie um workspace.
- Associar a pessoa criadora ao workspace como membro com papel `Owner`.
- Listar e acessar somente workspaces dos quais a pessoa seja membro ativo.
- Verificar autorização no backend em cada operação protegida.
- Criar testes para acesso permitido e negado entre workspaces.

### Fora deste incremento

- Convites e aceitação de convites.
- Administração completa de membros e alteração de papéis.
- Projetos, requisitos e casos de teste.
- Planos comerciais e limites de uso.
- Diferenciação funcional entre workspace pessoal e empresarial.
- Decisões ainda pendentes nos documentos de critérios de aceitação.

## 4. Diretrizes técnicas

- O banco MySQL será compartilhado entre workspaces, conforme a decisão registrada no `ADR-001-isolamento-multi-tenant.md`.
- Cada dado pertencente a um workspace deverá estar relacionado ao workspace correspondente.
- O backend deverá confirmar a associação e a permissão da pessoa antes de retornar ou alterar dados protegidos.
- A interface poderá ocultar ações indisponíveis, mas isso não substitui a autorização no backend.
- A distinção entre uso pessoal e empresarial será apenas visual, pelo nome do workspace; este incremento não deve criar um tipo funcional de workspace.
- Não incluir valores do `.env`, chaves, senhas ou outros segredos na documentação nem no Git.

## 5. Sequência de trabalho

### Etapa 1 — Verificar o estado do repositório

- Conferir a branch e o estado atual do Git.
- Revisar arquivos novos, modificados e ignorados.
- Confirmar que `.env` não será incluído no commit.
- Revisar o conteúdo do `docker-compose.yml` e manter suas credenciais limitadas ao ambiente local.

### Etapa 2 — Validar a conexão e as migrações

- Confirmar que o serviço MySQL do Docker está em execução.
- Confirmar que Laravel e Docker apontam para o mesmo banco de dados local.
- Consultar o estado das migrações antes de executar qualquer migração.
- Revisar as migrações que serão aplicadas e confirmar o banco de destino.
- Executar migrações somente depois dessas verificações.

### Etapa 3 — Inspecionar a aplicação antes de escolher a implementação

- Identificar a versão do Laravel e a estrutura atual do projeto.
- Verificar se já existe autenticação ou alguma configuração relacionada.
- Revisar rotas, modelos, controladores, migrações e testes existentes.
- Evitar adicionar dependências ou criar estruturas duplicadas sem necessidade.

### Etapa 4 — Definir o desenho mínimo

Antes de alterar o código, registrar os arquivos que serão criados ou modificados e detalhar:

- como a autenticação existente será aproveitada ou implementada;
- como serão representados workspaces e associações de membros;
- como será registrado o papel `Owner`;
- como cada operação identificará e autorizará o workspace;
- quais testes cobrirão acesso permitido e negado.

As entidades e os nomes de tabelas devem ser confirmados após a inspeção do projeto, sem pressupor que já existam.

### Etapa 5 — Implementar em partes pequenas

- Implementar somente a criação e a listagem/acesso autorizado a workspaces.
- Associar a pessoa criadora como `Owner` no momento da criação.
- Aplicar verificações no backend em todas as operações protegidas.
- Não implementar convites, gerenciamento completo de membros ou conteúdo de QA neste incremento.

### Etapa 6 — Testar e revisar

- Testar que uma pessoa não autenticada não pode criar ou acessar workspaces protegidos.
- Testar que a pessoa criadora consegue acessar o workspace e é registrada como `Owner`.
- Testar que uma pessoa membro consegue acessar somente workspaces dos quais participa.
- Testar que uma pessoa sem associação não consegue consultar nem alterar dados de outro workspace.
- Executar a suíte de testes disponível e revisar as alterações antes de propor um commit.
- Atualizar a documentação se o comportamento implementado divergir do plano.

## 6. Critérios de conclusão

O primeiro incremento poderá ser considerado concluído quando:

- a conexão do Laravel ao MySQL esperado tiver sido verificada;
- as migrações necessárias tiverem sido revisadas e executadas no banco correto;
- uma pessoa autenticada puder criar um workspace;
- a pessoa criadora for associada como `Owner`;
- o backend permitir acesso somente a membros autorizados;
- testes cobrirem operações permitidas e tentativas de acesso entre workspaces;
- nenhuma credencial local ou arquivo `.env` estiver incluído no Git;
- a implementação e a documentação tiverem sido revisadas antes do commit.

## 7. Relação com outros documentos

- `docs/decisions/workspaces-members-acceptance.md`
- `docs/decisions/ux-ui-workspaces-and-themes.md`
- `docs/decisions/user-flows-workspaces.md`
- `docs/decisions/ADR-001-isolamento-multi-tenant.md`
- `docs/decisions/mvp-scope-and-first-increment.md`

## 8. Regra de atualização

Atualizar este plano se o escopo, a ordem de implementação ou uma decisão aprovada mudar. Se a implementação revelar uma necessidade não prevista, registrar a proposta e confirmar a decisão antes de tratá-la como regra aprovada.
