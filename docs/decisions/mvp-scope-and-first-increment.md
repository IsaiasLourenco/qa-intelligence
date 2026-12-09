# Escopo do MVP e primeiro incremento funcional — QA Intelligence

## 1. Objetivo

Definir o escopo inicial do MVP e a ordem dos primeiros incrementos funcionais, mantendo as decisões acordadas separadas das propostas que ainda precisam de confirmação.

Este documento complementa os critérios de aceitação de workspaces e membros, os princípios de UX/UI e os fluxos de usuário. Não substitui esses documentos nem autoriza implementar decisões marcadas como pendentes.

## 2. Direção do produto

O QA Intelligence será uma aplicação SaaS para apoiar atividades de QA e organizar projetos e artefatos relacionados a testes.

No MVP, a prioridade é criar uma base segura e utilizável para:

1. autenticar usuários;
2. criar e acessar workspaces;
3. controlar a participação e as permissões dos membros;
4. organizar conteúdo de QA dentro dos workspaces;
5. verificar que os dados de um workspace não sejam acessíveis por quem não tem autorização.

## 3. Decisões acordadas para o MVP

### 3.1 Workspaces pessoais e empresariais

- Um workspace poderá ser usado por uma pessoa ou por uma equipe/empresa.
- No MVP, ambos usarão o mesmo modelo funcional e as mesmas regras de acesso.
- Não haverá comportamento diferente do sistema baseado em um tipo “pessoal” ou “empresarial”.
- O nome do workspace poderá ajudar as pessoas a identificá-lo, por exemplo, “José — Pessoal” ou “Equipe Acme”.
- O nome é apenas um identificador visual. Não deve determinar permissões, segurança, planos ou regras de negócio.

### 3.2 Autenticação e autorização

- A pessoa usa uma conta individual para entrar no sistema.
- Para criar ou acessar um workspace, precisa estar autenticada.
- A criação de um workspace associa a pessoa criadora a ele como `Owner`.
- A autorização é verificada no backend em cada operação protegida.
- O acesso depende da associação ativa da pessoa ao workspace e das permissões de seu papel.
- Ocultar uma tela ou um botão no frontend não substitui a autorização no backend.

### 3.3 Papéis acordados

| Papel | Permissão acordada |
|---|---|
| `Owner` | Controle total do workspace, incluindo membros, configurações, transferência de propriedade e exclusão. |
| `Admin` | Gerencia membros e conteúdo, mas não transfere a propriedade nem exclui o workspace. |
| `Member` | Cria e mantém projetos, requisitos e casos de teste; não administra membros. |
| `Viewer` | Consulta informações sem alterar conteúdo. |

O detalhamento de ações específicas por papel deve seguir os critérios de aceitação de workspaces e membros, incluindo as pendências ainda não aprovadas.

## 4. Escopo funcional proposto

### Incluído na direção do MVP

- Cadastro e autenticação de contas.
- Criação e listagem dos workspaces acessíveis à pessoa autenticada.
- Seleção do workspace ativo, quando a pessoa participar de mais de um.
- Associação da pessoa criadora como `Owner`.
- Autorização no backend por workspace e papel.
- Convites e gerenciamento de membros, conforme as regras que forem confirmadas.
- Organização de projetos e artefatos de QA dentro do workspace.
- Testes automatizados de acesso permitido e negado entre workspaces.
- Interface consistente, responsiva e acessível, com tema claro e escuro conforme os princípios de UX/UI.

### Fora da primeira etapa de implementação

- Planos comerciais, cobrança e limites de uso.
- Diferenciação funcional entre workspace pessoal e empresarial.
- Integrações externas não necessárias ao primeiro fluxo.
- Recursos avançados de auditoria além do mínimo necessário para identificar ações relevantes.
- Garantia de segurança “total”; a segurança será construída e verificada por camadas.

Esses itens poderão ser avaliados em incrementos posteriores, conforme as necessidades do produto.

## 5. Primeiro incremento funcional

### Objetivo

Validar um fluxo completo e pequeno, desde a autenticação até o acesso autorizado a um workspace, antes de ampliar o produto.

### Fluxo proposto

1. A pessoa cria uma conta ou entra com uma conta existente.
2. O sistema identifica os workspaces dos quais ela é membro.
3. Se não houver workspaces, o sistema oferece a criação de um.
4. A pessoa informa o nome do workspace e confirma a criação.
5. O sistema cria o workspace e registra a pessoa criadora como `Owner`.
6. A pessoa acessa o workspace criado.
7. O backend verifica a associação e o papel antes de permitir operações protegidas.
8. Uma pessoa sem associação ao workspace não consegue acessar seus dados, mesmo se tentar usar diretamente uma URL ou identificador.

### Resultado esperado

Ao final deste incremento:

- uma pessoa autenticada pode criar um workspace;
- a pessoa criadora torna-se `Owner` e membro;
- a aplicação distingue os workspaces aos quais a pessoa tem acesso;
- o backend bloqueia tentativas de acesso não autorizado;
- os testes cobrem acesso permitido e negado;
- a aplicação continua utilizável sem exigir que existam convites ou conteúdo de QA implementados.

## 6. Ordem sugerida de trabalho

### Etapa 1 — Revisar decisões e repositório

- Confirmar os documentos de critérios, UX/UI e fluxos de usuário.
- Verificar o estado do Git e identificar arquivos novos, modificados e ignorados.
- Não incluir arquivos locais ou credenciais no controle de versão.

### Etapa 2 — Preparar a fundação técnica

- Confirmar a conexão do Laravel ao MySQL do Docker.
- Validar a aplicação Laravel padrão e as migrações no banco correto.
- Confirmar que configurações e credenciais locais não serão publicadas.

### Etapa 3 — Planejar o primeiro incremento

Antes de implementar, detalhar:

- entidades e relacionamentos necessários;
- rotas ou operações envolvidas;
- regras de autorização;
- testes para os casos permitidos e negados;
- arquivos que serão criados ou alterados.

### Etapa 4 — Implementar e validar em partes pequenas

- Implementar somente o necessário para o primeiro fluxo.
- Executar testes e verificar os resultados.
- Revisar as alterações antes de sugerir um commit.
- Atualizar a documentação para refletir o comportamento realmente implementado.

### Etapa 5 — Avançar para membros e conteúdo

Depois de validar a criação e o acesso ao workspace, avançar para:

1. convites e aceitação;
2. administração de membros;
3. permissões detalhadas por papel;
4. projetos;
5. requisitos e casos de teste.

A ordem poderá ser revista conforme as decisões pendentes e os resultados dos testes.

## 7. Critérios para considerar o primeiro incremento pronto

- Uma pessoa não autenticada não consegue criar ou acessar workspaces protegidos.
- Uma pessoa autenticada pode criar um workspace válido.
- A pessoa criadora fica associada ao workspace como `Owner`.
- A pessoa consegue acessar somente workspaces dos quais seja membro.
- Uma pessoa sem associação não recebe dados protegidos do workspace.
- As verificações de autorização acontecem no backend.
- Existem testes para acesso autorizado e tentativas de acesso indevido.
- A conexão e as migrações do Laravel usam o MySQL esperado.
- Nenhuma credencial local é incluída no Git.

## 8. Decisões ainda pendentes

As decisões abaixo não devem ser tratadas como aprovadas sem confirmação:

- campos obrigatórios e regras de validação do nome do workspace;
- fluxo, validade e tratamento de convites;
- permissões administrativas detalhadas de `Owner` e `Admin`;
- regras para transferência de propriedade;
- comportamento de exclusão e retenção de dados;
- política de MFA;
- eventos e período de retenção da auditoria;
- planos comerciais e limites de uso.

## 9. Documentos relacionados

- `docs/decisions/workspaces-members-acceptance.md`
- `docs/decisions/ux-ui-workspaces-and-themes.md`
- `docs/decisions/user-flows-workspaces.md`
- `docs/decisions/ADR-001-isolamento-multi-tenant.md`
- `docs/decisions/README.md`

## 10. Regra de atualização

Este documento deve ser atualizado quando o escopo do MVP ou a ordem dos incrementos mudar. Decisões aprovadas devem ser refletidas também nos critérios de aceitação e nos fluxos de usuário relacionados.
