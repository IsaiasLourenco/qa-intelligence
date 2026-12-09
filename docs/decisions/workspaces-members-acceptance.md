# Critérios de aceitação — Workspaces e membros

## 1. Objetivo

Definir as regras de criação e acesso a workspaces, participação de membros, convites e permissões por papel no QA Intelligence.

Este documento registra as decisões acordadas e identifica o que ainda precisa ser definido. As regras marcadas como **Pendente** não devem ser tratadas como aprovadas nem implementadas como definitivas.

## 2. Conceitos

- **Conta de usuário:** identidade individual usada para entrar no sistema.
- **Workspace:** espaço de trabalho que reúne projetos e artefatos de QA. Pode atender a uma empresa/equipe ou a uma pessoa que use o produto individualmente.
- **Membro:** usuário que recebeu acesso a um workspace e aceitou o convite.
- **Papel:** conjunto de permissões de um membro dentro de um workspace.
- **Proprietário (`Owner`):** membro responsável pelo controle total do workspace.

Uma pessoa pode participar de vários workspaces e ter papéis diferentes em cada um.

### 2.1 Contas pessoais e de empresas

**Acordado:** um workspace pode ser usado por uma empresa/equipe ou por uma pessoa que compre o produto para uso individual.

O acesso será feito por uma conta individual. O workspace não terá uma senha compartilhada: cada pessoa entra com sua própria conta e só acessa os workspaces dos quais seja membro. Isso permite controlar permissões e identificar quem realizou cada ação.

**Pendente:** decidir se o cadastro do workspace terá um campo explícito de tipo — por exemplo, “pessoal” ou “empresa/equipe” — ou se essa distinção será apenas uma convenção de uso e nome.

## 3. Decisões acordadas

1. A pessoa precisa estar autenticada para criar ou acessar workspaces.
2. Quem cria um workspace torna-se automaticamente seu `Owner` e membro.
3. Depois da criação, só membros convidados e com convite aceito podem acessar o workspace.
4. O backend deve verificar a associação e as permissões em cada operação protegida. Esconder uma tela no frontend não é controle de segurança suficiente.
5. Os papéis do workspace são:
   - `Owner` — Proprietário;
   - `Admin` — Administrador;
   - `Member` — Membro;
   - `Viewer` — Leitor.
6. Limites de quantidade de workspaces poderão depender de planos se e quando os planos forem definidos.
7. As regras de acesso serão testadas tanto para operações autorizadas quanto para tentativas de acesso indevido.
8. A segurança será tratada em camadas: autenticação da conta, autenticação multifator (MFA), autorização por papel, isolamento dos dados, auditoria e testes de acesso entre workspaces. Não será prometida segurança “total”.

## 4. Papéis e permissões

| Ação | Owner | Admin | Member | Viewer |
|---|---:|---:|---:|---:|
| Visualizar dados do workspace | Sim | Sim | Sim | Sim |
| Criar, consultar, atualizar e excluir projetos, requisitos e casos de teste | Sim | Sim | Sim | Não |
| Administrar membros e convites | Sim | Sim | Não | Não |
| Alterar configurações do workspace | Sim | Não | Não | Não |
| Transferir a propriedade do workspace | Sim | Não | Não | Não |
| Excluir o workspace | Sim | Não | Não | Não |

**Acordado:** `Owner` tem controle total do workspace; `Admin` administra membros e conteúdo, mas não transfere a propriedade nem exclui o workspace; `Member` mantém conteúdo, mas não administra membros; `Viewer` pode consultar, sem alterar.

**Pendente:** definir se há configurações específicas que um `Admin` poderá alterar futuramente. Até essa decisão, a permissão de alterar configurações fica restrita ao `Owner`.

## 5. Critérios de aceitação

### CA-01 — Criar um workspace

**Dado** que uma pessoa possui uma conta autenticada
**Quando** cria um workspace com os dados obrigatórios válidos
**Então** o sistema cria o workspace
**E** associa a pessoa ao workspace como membro
**E** atribui a ela o papel `Owner`
**E** registra quem criou o workspace e quando.

**Dado** que a pessoa não está autenticada
**Quando** tenta criar um workspace
**Então** o sistema não cria o workspace
**E** exige autenticação.

**Pendente:** definir os campos obrigatórios, as regras para o nome e se haverá alguma confirmação adicional.

### CA-02 — Acessar um workspace

**Dado** que a pessoa está autenticada e é membro do workspace
**Quando** solicita uma operação permitida pelo seu papel
**Então** o backend verifica sua associação e suas permissões
**E** permite a operação somente se estiver autorizada.

**Dado** que a pessoa não é membro ou que sua associação não está ativa
**Quando** tenta consultar ou alterar dados do workspace
**Então** o backend nega o acesso
**E** não revela dados protegidos daquele workspace.

### CA-03 — Isolar dados entre workspaces

**Dado** que um usuário é membro do workspace A, mas não do workspace B
**Quando** tenta acessar uma URL, identificador ou operação referente ao workspace B
**Então** o backend nega o acesso
**E** nenhum dado do workspace B é retornado ou alterado.

Esse critério deve ser testado também por requisições diretas à API, sem depender da interface.

### CA-04 — Convidar um membro

**Dado** que a pessoa é `Owner` ou `Admin` de um workspace
**Quando** convida alguém
**Então** o sistema registra um convite associado àquele workspace
**E** o convite não concede acesso antes de ser aceito
**E** o sistema registra quem enviou o convite.

**Dado** que a pessoa é `Member` ou `Viewer`
**Quando** tenta convidar alguém ou administrar membros
**Então** o backend nega a operação.

**Pendente:** definir se o convite será enviado por e-mail, sua validade, como será aceito, se poderá ser reenviado e como tratar e-mails que já pertencem a contas existentes.

### CA-05 — Aceitar um convite

**Dado** que um usuário autenticado tem um convite válido
**Quando** aceita o convite
**Então** o sistema cria ou ativa a associação dele ao workspace
**E** atribui o papel concedido no convite
**E** registra a aceitação.

**Dado** que o convite expirou, foi cancelado ou não corresponde ao usuário autenticado
**Quando** alguém tenta aceitá-lo
**Então** o sistema não concede acesso.

**Pendente:** definir se o usuário deve entrar com o mesmo e-mail que recebeu o convite e como tratar convites expirados ou cancelados.

### CA-06 — Alterar ou remover membros

**Dado** que a pessoa é `Owner` ou `Admin`
**Quando** administra um membro, respeitando as permissões aprovadas
**Então** o backend valida o papel de quem está fazendo a alteração
**E** registra a alteração relevante.

**Dado** que a pessoa é `Member` ou `Viewer`
**Quando** tenta alterar papéis, convites ou associações de membros
**Então** o backend nega a operação.

**Pendente:** definir se um `Admin` pode alterar o papel de outros administradores e quais papéis pode conceder. Um `Admin` nunca poderá transferir a propriedade nem excluir o workspace.

### CA-07 — Transferir a propriedade

**Dado** que o usuário atual é `Owner`
**Quando** transfere a propriedade para um membro autorizado e confirma a operação
**Então** o novo proprietário recebe o papel `Owner`
**E** a alteração fica registrada
**E** o usuário anterior recebe o papel definido pela regra aprovada.

**Dado** que a pessoa não é `Owner`
**Quando** tenta transferir a propriedade
**Então** o backend nega a operação.

**Pendente:** definir se haverá sempre um único `Owner`, qual papel o proprietário anterior receberá e como impedir que o workspace fique sem proprietário.

### CA-08 — Excluir um workspace

**Dado** que a pessoa é `Owner`
**Quando** solicita a exclusão do workspace
**Então** o backend valida o papel
**E** o sistema exige confirmação explícita
**E** a operação fica registrada.

**Dado** que a pessoa não é `Owner`
**Quando** tenta excluir o workspace
**Então** o backend nega a operação.

**Pendente:** definir se a exclusão será imediata ou reversível por um período e o que acontecerá com projetos, requisitos, casos de teste, convites e registros de auditoria associados.

### CA-09 — Autenticação e MFA

**Acordado:** a segurança do produto será construída em camadas. A autenticação da conta e o MFA fazem parte dessas camadas. O MFA não substitui as verificações de associação ao workspace e de permissão em cada operação protegida.

**Pendente:** definir se o MFA será opcional ou obrigatório e se será obrigatório para todos ou somente para papéis privilegiados, como `Owner` e `Admin`.

### CA-10 — Auditoria e testes

Operações relevantes devem permitir identificar, no mínimo, o usuário responsável, o workspace relacionado, a ação e o momento em que ocorreu. O escopo exato dos registros de auditoria ainda precisa ser definido.

Os testes devem cobrir, no mínimo:

- criação de workspace por pessoa autenticada;
- bloqueio da criação por pessoa não autenticada;
- acesso permitido a membros conforme seu papel;
- acesso negado a não membros;
- tentativas de acesso entre workspaces;
- convite sem acesso antes da aceitação;
- operações administrativas bloqueadas para `Member` e `Viewer`;
- transferência de propriedade permitida somente ao `Owner`;
- exclusão do workspace permitida somente ao `Owner`.

## 6. Decisões pendentes antes da implementação

1. O workspace terá um tipo explícito, como pessoal ou empresa/equipe?
2. Quais dados serão obrigatórios ao criar um workspace?
3. Como funcionará o convite e qual será sua validade?
4. Quais papéis um `Admin` poderá atribuir ou modificar?
5. A propriedade será sempre única? Qual será o papel do proprietário anterior após a transferência?
6. O que acontecerá com os dados após a exclusão de um workspace?
7. O MFA será opcional ou obrigatório, e para quais usuários?
8. Quais eventos serão registrados na auditoria?

## 7. Fora do escopo desta etapa

- Implementar autenticação ou MFA.
- Criar telas de workspace ou de gerenciamento de membros.
- Implementar convites.
- Definir planos comerciais ou limites de uso.
- Implementar funcionalidades de projetos, requisitos ou casos de teste.
- Fazer alterações no Git ou executar comandos no ambiente local.
