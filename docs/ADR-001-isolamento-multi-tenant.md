# ADR-001: Isolamento de dados entre workspaces

- **Status:** Aceita
- **Data:** 2026-12-08

## Contexto

O QA Intelligence será uma aplicação SaaS com múltiplos workspaces. Cada workspace poderá possuir projetos, requisitos e casos de teste próprios. Os dados de um workspace não podem ser acessados por usuários sem a devida autorização.

Para o MVP, precisamos definir como armazenar e isolar esses dados sem introduzir complexidade desnecessária.

## Decisão

O MVP utilizará um **banco de dados MySQL compartilhado** entre os workspaces.

Os registros pertencentes a um workspace deverão estar associados a ele por meio de relacionamentos e identificadores apropriados. O backend será responsável por aplicar a autorização e o escopo do workspace em todas as operações de leitura e escrita.

O isolamento será verificado por testes automatizados, incluindo testes que confirmem que usuários de um workspace não conseguem acessar dados de outro.

## Alternativas consideradas

- **Um banco de dados separado por workspace:** oferece maior separação física, mas aumenta a complexidade de provisionamento, manutenção e migrações. Não será adotado no MVP.
- **Um banco compartilhado com isolamento aplicado somente no frontend:** foi descartado, pois a interface não é uma barreira de segurança confiável.

## Consequências

- O início do desenvolvimento e a operação do MVP ficam mais simples.
- A aplicação assume a responsabilidade de aplicar corretamente o escopo e as permissões de workspace no backend.
- Os testes automatizados deverão cobrir tentativas de acesso entre workspaces.
- A possibilidade de separar bancos poderá ser reavaliada se requisitos de segurança, escala ou operação justificarem essa mudança.
