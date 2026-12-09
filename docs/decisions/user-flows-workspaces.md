# Fluxos de usuário — Autenticação e workspaces

## 1. Objetivo

Descrever os principais fluxos de entrada, criação e acesso a workspaces no QA Intelligence. Este documento transforma os critérios de aceitação e os princípios de UX/UI em jornadas compreensíveis, antes da implementação de telas ou código.

Este documento não substitui:

- os critérios de aceitação de workspaces e membros;
- os princípios de UX/UI para workspaces e temas;
- as decisões arquiteturais registradas em ADRs.

As regras marcadas como **Pendente** ainda não foram aprovadas pelo proprietário do produto e não devem ser implementadas como decisões definitivas.

## 2. Estado das decisões

### 2.1 Acordado

- Uma pessoa usa uma conta individual para autenticar-se no sistema.
- Um workspace pode ser usado por uma pessoa individualmente ou por uma empresa/equipe.
- Um workspace não possui uma senha compartilhada própria.
- Uma pessoa só pode acessar workspaces dos quais seja membro ativo.
- Quem cria um workspace autenticado torna-se seu `Owner` e primeiro membro.
- O acesso de uma pessoa convidada só é concedido depois que ela aceita um convite válido.
- As permissões são verificadas no backend em cada operação protegida.
- Os papéis são `Owner`, `Admin`, `Member` e `Viewer`.
- A interface deve deixar claro em qual workspace a pessoa está e quais ações seu papel permite.
- O produto deve oferecer suporte a temas claro e escuro.
- Segurança deve ser tratada em camadas; não se deve prometer segurança “total”.

### 2.2 Pendente

- Campos obrigatórios e regras de validação na criação de conta.
- Método de autenticação e opções de recuperação de conta.
- Se MFA será obrigatório para todas as contas ou apenas para determinados papéis.
- Campos obrigatórios, limites e regras de nome para um workspace.
- Fluxo técnico de envio, expiração, reenvio, cancelamento e aceite de convites.
- Como tratar um convite enviado para um e-mail que ainda não possui conta.
- Papel concedido por padrão a uma pessoa convidada.
- Se a pessoa poderá participar de vários workspaces e como escolher o workspace ativo.
- Preferência inicial e persistência da escolha entre tema claro, escuro ou automático.
- Regras de planos e limites de quantidade de workspaces.

## 3. Papéis e permissões acordados

| Papel | Permissões acordadas |
|---|---|
| `Owner` | Controle total do workspace, incluindo membros, configurações, transferência de propriedade e exclusão. |
| `Admin` | Gerencia membros e conteúdo, mas não transfere a propriedade nem exclui o workspace. |
| `Member` | Cria e mantém projetos, requisitos e casos de teste; não administra membros. |
| `Viewer` | Consulta informações, sem alterar conteúdo. |

**Pendente:** definir se “manter conteúdo” significa criar, consultar, atualizar e excluir todos os tipos de conteúdo, e detalhar as permissões administrativas de cada papel.

## 4. Jornada principal: primeira visita

1. A pessoa abre o QA Intelligence.
2. O sistema apresenta uma opção clara para entrar ou criar uma conta.
3. A pessoa autentica-se ou conclui o cadastro.
4. Após a autenticação, o sistema verifica a participação da pessoa em workspaces.
5. O próximo passo depende do resultado:
   - se a pessoa já participa de um ou mais workspaces, o sistema apresenta os workspaces aos quais tem acesso;
   - se a pessoa não participa de nenhum workspace, o sistema apresenta uma opção para criar um workspace e, quando aplicável, informa como aceitar um convite recebido.
6. O sistema não apresenta nem revela workspaces aos quais a pessoa não tem acesso.

**Pendente:** definir o fluxo detalhado de autenticação, cadastro e recuperação de conta.

## 5. Jornada: criar um workspace

### Pré-condições

- A pessoa está autenticada.
- A criação é permitida conforme as regras vigentes do produto e do plano, se houver.

### Fluxo principal

1. A pessoa escolhe **Criar workspace**.
2. O sistema apresenta um formulário com os campos obrigatórios aprovados.
3. A pessoa informa os dados e confirma a criação.
4. O backend valida a autenticação e os dados enviados.
5. O sistema cria o workspace.
6. O sistema registra a pessoa como membro e atribui o papel `Owner`.
7. O sistema abre o workspace recém-criado.
8. A interface identifica claramente o workspace ativo e o papel da pessoa.

### Resultado esperado

- O workspace existe.
- A pessoa que o criou é seu proprietário e membro.
- A pessoa pode executar ações permitidas ao `Owner`.
- Nenhuma outra pessoa recebe acesso automaticamente.

### Tratamento de falhas

- Se a pessoa não estiver autenticada, a criação não acontece e o sistema exige autenticação.
- Se os dados forem inválidos, o sistema explica como corrigir o formulário sem perder informações desnecessariamente.
- Se a criação falhar, o sistema informa que o workspace não foi criado e evita apresentar um estado de sucesso incorreto.

**Pendente:** definir os campos do formulário, a confirmação de criação e os limites aplicáveis.

## 6. Jornada: pessoa com convite

### Pré-condições

- Existe um convite válido para um workspace.
- A pessoa autenticada corresponde à identidade a quem o convite foi destinado, conforme a regra de identidade que ainda precisa ser aprovada.

### Fluxo principal proposto

1. A pessoa abre o convite recebido.
2. Se ainda não estiver autenticada, entra ou cria uma conta.
3. O sistema valida o convite e a identidade autenticada.
4. O sistema apresenta o nome do workspace e o papel oferecido, sem expor dados privados do workspace antes da aceitação.
5. A pessoa escolhe aceitar ou recusar o convite.
6. Se aceitar, o sistema ativa sua associação ao workspace.
7. O sistema registra a aceitação e o momento em que ocorreu.
8. O workspace passa a aparecer entre os espaços acessíveis à pessoa.

### Regras de segurança

- Receber ou abrir um convite não concede acesso ao workspace.
- Um convite expirado, cancelado ou destinado a outra identidade não concede acesso.
- O backend valida o convite no momento do aceite.
- Uma pessoa sem associação ativa não pode consultar dados do workspace por URL, identificador ou chamada direta à API.

**Pendente:** aprovar a correspondência entre convite e conta, o prazo de validade, o papel oferecido e o tratamento de convites inválidos.

## 7. Jornada: entrar em um workspace

1. A pessoa está autenticada.
2. O sistema mostra apenas workspaces dos quais ela é membro ativo.
3. A pessoa escolhe um workspace.
4. O sistema define o workspace como contexto ativo da interface.
5. As telas e ações exibidas respeitam o papel da pessoa naquele workspace.
6. O backend valida a associação e a permissão em cada operação protegida.

### Regra essencial

A seleção de um workspace na interface não é uma autorização. O backend deve verificar a associação e a permissão mesmo quando a requisição é enviada diretamente, sem usar a interface.

### Vários workspaces

Uma conta pode participar de mais de um workspace e pode ter papéis diferentes em cada um. A interface deve identificar o workspace ativo e reduzir o risco de a pessoa executar uma ação no espaço errado.

**Pendente:** decidir se o sistema abre o último workspace usado, apresenta uma tela de seleção ou aplica outra regra.

## 8. Jornada: alternar de workspace

1. A pessoa solicita a troca pelo seletor de workspace.
2. O sistema apresenta somente workspaces acessíveis àquela conta.
3. A pessoa seleciona outro workspace.
4. O sistema atualiza o contexto visual e os dados apresentados.
5. Cada nova operação é autorizada no backend para o workspace selecionado.

A troca de contexto não deve reaproveitar permissões de outro workspace. O papel é verificado separadamente em cada workspace.

## 9. Jornada: remover ou desativar um membro

### Comportamento esperado

1. Uma pessoa com permissão administrativa abre a gestão de membros.
2. Seleciona o membro e solicita a remoção ou desativação.
3. O backend verifica a associação, o papel de quem solicita e as regras aplicáveis.
4. O sistema confirma a operação conforme a regra aprovada.
5. O sistema registra a alteração relevante.
6. A pessoa removida deixa de acessar os dados do workspace em operações seguintes.

### Acesso após remoção

- A interface deve deixar de listar o workspace para a pessoa removida.
- O backend deve negar novas operações protegidas daquela pessoa no workspace.
- Uma sessão ou tela já aberta não pode ser considerada prova de autorização.

**Pendente:** decidir se a remoção é imediata, se existe suspensão reversível e como tratar ações em andamento.

## 10. Jornada: permissões por papel na interface

A interface pode ocultar, desabilitar ou explicar ações que a pessoa não pode executar. Isso melhora a clareza, mas não substitui a autorização no backend.

| Situação | Comportamento esperado da interface | Verificação obrigatória |
|---|---|---|
| `Owner` executa ação permitida | Apresentar a ação disponível e explicar efeitos importantes. | Validar no backend que a pessoa é `Owner` do workspace. |
| `Admin` executa ação administrativa permitida | Apresentar somente as ações aprovadas para `Admin`. | Validar no backend as permissões exatas de `Admin`. |
| `Member` administra membros | Não apresentar a ação como disponível; se tentar acessar diretamente, explicar que não tem permissão. | Negar a operação no backend. |
| `Viewer` tenta alterar conteúdo | Usar controles somente para consulta e comunicar que não há permissão de edição. | Negar qualquer escrita no backend. |
| Não membro tenta acessar um workspace | Não listar o workspace nem revelar seus dados. | Negar leitura e escrita no backend. |

**Pendente:** definir o formato exato das mensagens de acesso negado e se haverá uma tela dedicada ou retorno contextual.

## 11. Tema claro e escuro

### Princípios acordados

- A experiência deve oferecer aparência clara e escura.
- A escolha do tema não altera permissões nem o acesso aos dados.
- A interface deve manter legibilidade, contraste, estados de foco e consistência nos dois temas.
- A aparência deve funcionar em todas as áreas do produto, sem criar interfaces separadas por tipo de workspace.

### Comportamento proposto

1. A pessoa escolhe um tema nas preferências da conta.
2. A interface aplica o tema às telas do produto.
3. O tema não altera os demais membros nem as configurações do workspace.

**Pendente:** decidir se a opção inicial será clara, escura ou automática conforme o sistema operacional e onde a preferência será armazenada.

## 12. Diferenças entre uso pessoal e empresarial

### Princípio acordado

Um workspace pode ser usado por uma pessoa individualmente ou por uma empresa/equipe. A experiência deve compartilhar os mesmos fundamentos e não criar diferenças artificiais sem uma necessidade real.

### Diretriz de produto

- O tipo de uso não deve alterar a autenticação individual de cada pessoa.
- A segurança e a autorização são aplicadas por membro e por workspace.
- Convites e papéis permitem colaboração em equipe sem compartilhar credenciais.
- A interface pode apoiar diferentes contextos por meio do nome e das informações do workspace, sem presumir que um workspace pessoal precisa de permissões ou aparência diferentes.

**Pendente:** decidir se haverá um campo explícito de tipo de workspace ou se essa distinção será apenas uma convenção de uso.

## 13. Estados que a experiência deve tratar

| Estado | Resposta esperada |
|---|---|
| Conta autenticada sem workspaces | Explicar as opções disponíveis para criar um workspace ou aceitar um convite. |
| Convite inválido ou expirado | Informar que o convite não pode ser aceito e não conceder acesso. |
| Workspace sem acesso para a pessoa | Não revelar seus dados; informar que a pessoa não tem permissão quando apropriado. |
| Falha de conexão com o backend | Informar que a ação não foi concluída e permitir nova tentativa segura. |
| Ação não permitida pelo papel | Explicar a restrição sem depender apenas de ocultar um botão. |
| Workspace removido ou indisponível | Não mostrar dados em cache como se o acesso ainda fosse válido. |
| Vários workspaces disponíveis | Identificar claramente o workspace ativo e permitir seleção entre os espaços autorizados. |

## 14. Requisitos transversais de segurança e UX

- Toda operação protegida é autorizada no backend.
- Os dados de um workspace não podem ser acessados por um membro de outro workspace sem uma associação válida.
- Uma conta individual identifica quem realizou cada ação; credenciais não devem ser compartilhadas entre membros.
- A interface deve identificar o workspace ativo nas áreas em que isso ajude a evitar erros.
- A interface deve apresentar estados de carregamento, sucesso, erro e falta de permissão de forma compreensível.
- As permissões devem ser consistentes entre navegação, telas, endpoints e operações de dados.
- As ações relevantes de membros e propriedade devem ser auditáveis, conforme o escopo de auditoria a definir.
- MFA, autorização, isolamento de dados, auditoria e testes são camadas distintas; nenhuma substitui as demais.

## 15. Cenários mínimos de validação

1. Uma pessoa autenticada cria um workspace e torna-se `Owner`.
2. Uma pessoa não autenticada não consegue criar um workspace.
3. Uma pessoa membro acessa somente os workspaces dos quais participa.
4. Uma pessoa que não é membro não acessa os dados, mesmo usando uma URL ou chamada direta à API.
5. Um convite não concede acesso antes de ser aceito.
6. Um convite inválido, expirado ou destinado a outra identidade não concede acesso.
7. Um `Member` não administra membros.
8. Um `Viewer` não altera conteúdo.
9. Um `Admin` não transfere a propriedade nem exclui o workspace.
10. A remoção de uma associação impede novas operações protegidas daquela pessoa.
11. Alternar de workspace não permite reutilizar as permissões de outro contexto.
12. A troca entre tema claro e escuro não altera permissões nem dados.
13. A interface não mostra como concluída uma operação que falhou no backend.

## 16. Decisões necessárias antes de implementar os fluxos

1. Quais métodos de autenticação e recuperação de conta serão usados no MVP?
2. MFA será obrigatório para todos ou para papéis privilegiados?
3. Quais dados são necessários para criar uma conta?
4. Quais dados são necessários para criar um workspace?
5. Convites serão enviados por e-mail? Qual será sua validade?
6. O aceite exige uma conta com o mesmo e-mail que recebeu o convite?
7. Qual papel será oferecido por padrão em um convite?
8. Como a pessoa escolhe o workspace inicial quando participa de vários?
9. Como serão removidos, suspensos ou reativados membros?
10. O tema inicial será claro, escuro ou automático?
11. A preferência de tema será por conta ou por dispositivo?
12. O workspace terá um tipo explícito, como pessoal ou empresarial?
13. Quais limites de workspaces ou membros poderão depender de planos?

## 17. Fora do escopo deste documento

- Implementar telas, rotas, APIs ou componentes.
- Definir tecnologias de autenticação ou MFA.
- Aprovar campos de cadastro, workspace ou convite que ainda estejam pendentes.
- Definir planos comerciais e limites de uso.
- Definir o modelo completo de auditoria.
- Substituir os critérios de aceitação ou as decisões arquiteturais existentes.
