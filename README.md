# Weslem Santos

**Estudante de Engenharia de Software na Católica SC** (conclusão prevista em 2028) · Analista de Melhoria Contínua na Opty · Joinville/SC

Construo aplicações web e APIs, da modelagem do banco à interface. No trabalho, uso SQL, integrações via Web Services, BI e automação para resolver problemas de processo.

Antes da tecnologia, passei mais de 6 anos em compras, 5 deles na Bosch, com SAP e TOTVS Protheus. Por isso começo pelo problema de negócio, antes do código.

## Projetos

### [Arvion](https://arvionjus.com.br) · em pré-lançamento
Sistema de atendimento jurídico por WhatsApp para escritórios de advocacia, que desenvolvo com um sócio. Uma assistente com IA faz a triagem, e a equipe acompanha tudo em um painel web. O código é privado.

- Um só sistema para vários escritórios, com dados isolados no banco (Row-Level Security do PostgreSQL)
- Fila de mensagens gravada no banco, para não perder conversa se o servidor reiniciar
- A IA extrai e resume; o fluxo é decidido por código, com saída estruturada e validada
- Login em duas etapas, documentos cifrados, registro de acessos e testes automatizados

`TypeScript` `Node.js` `Fastify` `PostgreSQL` `React` `Claude API` `WhatsApp Cloud API` `Docker` `Vitest`

### CorteCerto · em desenvolvimento
Sistema para mercados, açougues e frigoríficos descobrirem o custo real de cada corte na desossa. A partir do valor pago e do peso dos cortes, calcula custo, preço mínimo e preço sugerido por quilo. Desenvolvo em dupla, e o código é privado.

- Motor de cálculo em TypeScript puro, separado do framework e com testes unitários
- Cada compra guarda os custos e impostos do dia, então mudar um preço hoje não altera resultados antigos
- Várias empresas no mesmo sistema, com acesso por papel e histórico de alterações
- Testes de ponta a ponta com PostgreSQL real e integração contínua no GitHub Actions

`TypeScript` `NestJS` `TypeORM` `PostgreSQL` `React` `TanStack Query` `Docker` `Jest`

### [MusicVibe](https://github.com/weslem-dev/musicvibe)
Plataforma full stack para publicar e ouvir música autoral: upload, streaming com `Range`, playlists, busca, notificações, denúncias e painel de administração.

`Node.js` `Express` `Sequelize` `MySQL` `JWT` `Vue 3` `Pinia`

### [MusicVibe: estudo de arquitetura](https://github.com/weslem-dev/musicvibe-ddd)
Projeto de arquitetura do MusicVibe em DDD e hexagonal: contextos delimitados, diagramas C4 e estrutura de camadas. É um esqueleto de estudo, sem a implementação.

`DDD` `Arquitetura hexagonal` `C4`

## Tecnologias

| Área | Tecnologias |
|---|---|
| **Back-end** | Node.js, TypeScript, Express, NestJS, Fastify, C#, .NET |
| **Front-end** | JavaScript, React, Vue, HTML, CSS |
| **Dados** | SQL, PostgreSQL, MySQL, BI |
| **Arquitetura e ferramentas** | REST, DDD, integrações, Docker, Git, BPMN |

## Contato

[LinkedIn](https://www.linkedin.com/in/weslem-santos-083139212/)
