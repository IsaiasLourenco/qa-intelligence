# QA Intelligence

**Inteligência artificial aplicada à qualidade de software.**

O **QA Intelligence** é uma plataforma SaaS em desenvolvimento para apoiar profissionais e equipes de QA ao longo do ciclo de qualidade de software — da análise de requisitos à criação, revisão, execução e documentação de testes.

A inteligência artificial será usada como ferramenta de apoio. A análise, revisão e aprovação dos resultados permanecem sob responsabilidade dos profissionais.

> **Status:** planejamento e documentação. A implementação do MVP ainda não começou.

## Objetivos

- Apoiar a análise de requisitos de software.
- Ajudar na criação e revisão de casos de teste.
- Organizar artefatos de QA por workspace e projeto.
- Permitir que profissionais revisem e editem o conteúdo gerado com auxílio de IA.
- Construir uma base segura, modular e evolutiva para o produto.

## Escopo inicial do MVP

1. Autenticação de usuários.
2. Criação e gerenciamento de workspaces.
3. Cadastro de projetos.
4. Cadastro de requisitos.
5. Análise de requisitos com auxílio de IA.
6. Geração assistida de casos de teste.
7. Revisão e edição de casos de teste por usuários.
8. Armazenamento e exportação dos casos de teste.

A automação de testes com Selenium está prevista para uma etapa posterior.

## Tecnologias planejadas

- **Backend:** PHP 8.x e Laravel
- **Frontend:** React e TypeScript
- **Banco de dados:** MySQL
- **Ambiente:** Docker
- **Controle de versão:** Git e GitHub

As escolhas poderão ser refinadas durante a especificação técnica, mantendo as decisões arquiteturais documentadas.

## Arquitetura

A proposta inicial é um **monólito modular**, evitando a complexidade prematura de microserviços.

Módulos conceituais:

- Identity
- Workspace
- Project
- Requirements
- AI Engine
- Test Management
- Reporting
- Audit

A integração com inteligência artificial será isolada em uma camada própria, permitindo adicionar ou substituir fornecedores sem acoplar o restante da aplicação a um serviço específico. Não está previsto treinar um modelo próprio no MVP.

## Segurança e isolamento de dados

A segurança será considerada desde o início do projeto. Entre os princípios previstos estão:

- Isolamento de dados entre workspaces garantido pelo backend.
- Controle de acesso baseado em papéis (RBAC).
- Auditoria de operações relevantes.
- Proteção de credenciais e chaves de API.
- Nenhuma chave de fornecedor de IA exposta no frontend ou versionada no Git.

## Estrutura planejada do repositório

```text
qa-intelligence/
├── backend/
├── frontend/
├── docs/
│   ├── architecture/
│   ├── requirements/
│   ├── decisions/
│   └── plans/
├── docker/
├── docker-compose.yml
└── README.md
```

A estrutura será criada gradualmente, conforme a especificação técnica e a preparação do ambiente forem concluídas.

## Princípios do projeto

- A IA auxilia; o profissional de QA revisa e aprova.
- O backend é responsável por segurança e isolamento dos dados.
- A arquitetura deve evoluir sem complexidade desnecessária.
- Decisões técnicas importantes devem ser registradas em ADRs.
- Funcionalidades devem ser acompanhadas de testes.
- O desenvolvimento deve ocorrer em etapas pequenas, com commits objetivos.

## Ambiente de desenvolvimento

O desenvolvimento está planejado para Windows, com Visual Studio Code e Docker.

As instruções de instalação e execução local serão adicionadas após a definição da estrutura inicial e a preparação do ambiente Docker.

## Idioma

A interface e a documentação inicial serão desenvolvidas em português. A arquitetura deverá permitir a inclusão de inglês futuramente.

## Repositório

[IsaiasLourenco/qa-intelligence](https://github.com/IsaiasLourenco/qa-intelligence)
