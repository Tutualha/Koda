
<p align="center">
  <img src="docs/logo.png" alt="Logo do Koda" width="220">
</p>

# Koda

Plataforma colaborativa de gestão de tarefas em estilo **Kanban**, com revisão de trechos de código. Equipes organizam sprints, movem cards em tempo real e comentam em linhas específicas do código.

> **Status:** em planejamento. Este documento descreve o que será construído.

## Funcionalidades

- **Login com GitHub** (OAuth)
- **Quadros Kanban** com colunas, cards e sprints
- **Tempo real:** mudanças aparecem na tela de todos sem recarregar
- **Code review:** comentários em linhas específicas de um trecho de código
- **Permissões** por papel (Admin e Membro)
- **Histórico** de alterações: quem fez o quê e quando

## Stack

| Camada | Tecnologia | Motivo |
|---|---|---|
| Linguagem | TypeScript | Uma linguagem no front e no back, com tipos compartilhados |
| Front-end | React + Vite | Ecossistema grande e configuração simples |
| Estilo | Tailwind CSS | Agilidade para montar a interface |
| Drag and drop | dnd-kit | Movimentação de cards e colunas |
| Estado do servidor | TanStack Query | Cache e atualização otimista |
| Exibição de código | CodeMirror | Numeração de linhas e destaque de sintaxe |
| Back-end | NestJS (Node.js) | Módulos organizados, com Guards para permissões |
| Tempo real | Socket.IO | WebSockets com salas e reconexão |
| Autenticação | Passport (GitHub OAuth) | Integração direta com o NestJS |
| Banco de dados | PostgreSQL | Dados relacionais e transações |
| ORM | Prisma | Migrations e consultas tipadas |
| Testes | Vitest, Supertest, Playwright | Unitários, API e ponta a ponta |
| Ambiente | Docker Compose | Banco local com um comando |
| CI/CD | GitHub Actions | Verificações a cada Pull Request |

## Arquitetura

Um monólito modular em um monorepo. É suficiente para o projeto e bem mais simples que microsserviços.

```mermaid
flowchart LR
    U[Navegador<br/>React] -- REST / HTTPS --> A[API<br/>NestJS]
    U <-- WebSocket --> A
    A -- Prisma --> D[(PostgreSQL)]
    A -- OAuth --> G[GitHub]
```

### Estrutura de pastas

```
koda/
├── apps/
│   ├── web/                 # React
│   │   └── src/features/    # auth, boards, cards, review
│   └── api/                 # NestJS
│       ├── prisma/          # schema e migrations
│       └── src/modules/     # auth, users, boards, cards,
│                            # comments, activity, realtime
├── packages/
│   └── shared/              # tipos e validações (Zod)
├── .github/workflows/ci.yml
└── docker-compose.yml
```

### Fluxo de movimentação de um card

1. O front move o card na hora (atualização otimista).
2. Envia `PATCH /cards/:id/move` com a nova coluna, a posição e a versão do card.
3. A API valida a sessão, o papel do usuário e a versão.
4. Em uma única transação, atualiza o card e grava o histórico.
5. Depois de salvar, emite `card:moved` para a sala do quadro.
6. Se houver erro, o front desfaz a mudança e recarrega o quadro.

### Decisões técnicas

- **Escrita por REST, avisos por WebSocket.** Validação e permissões ficam concentradas na API.
- **Posição dos cards com indexação fracionária**, para não renumerar a coluna inteira a cada movimento.
- **Controle de concorrência por versão.** Se duas pessoas moverem o mesmo card, a segunda recebe `409 Conflict`.
- **Trechos de código imutáveis.** Uma edição cria uma nova revisão, e os comentários continuam apontando para a linha certa.
- **Sessão em cookie `httpOnly`**, com proteção contra CSRF.
- **Reconexão:** ao reconectar, o front busca o estado atual do quadro.

## Modelo de dados

```mermaid
erDiagram
    USER ||--o{ MEMBERSHIP : possui
    BOARD ||--o{ MEMBERSHIP : tem
    BOARD ||--o{ SPRINT : planeja
    BOARD ||--o{ COLUMN : contem
    COLUMN ||--o{ CARD : contem
    SPRINT |o--o{ CARD : agrupa
    CARD ||--o{ SNIPPET : anexa
    SNIPPET ||--o{ COMMENT : recebe
    USER ||--o{ COMMENT : escreve
    BOARD ||--o{ ACTIVITY : registra
    USER ||--o{ ACTIVITY : executa
```

## Permissões

O papel é definido **por quadro**, na tabela `Membership`.

| Ação | Admin | Membro |
|---|:---:|:---:|
| Ver o quadro e o histórico | ✅ | ✅ |
| Criar, editar e mover cards | ✅ | ✅ |
| Comentar no código | ✅ | ✅ |
| Gerenciar colunas e sprints | ✅ | ❌ |
| Convidar e remover membros | ✅ | ❌ |
| Excluir o quadro | ✅ | ❌ |

As regras são aplicadas no servidor, tanto na API REST quanto na entrada das salas WebSocket. Quem não é membro não tem acesso.

## Como rodar (previsto)

Pré-requisitos: Node.js (versão LTS), pnpm, Docker e um [OAuth App no GitHub](https://github.com/settings/developers).

No OAuth App, use como callback `http://localhost:3000/auth/github/callback`.

```bash
git clone https://github.com/SEU_USUARIO/koda.git
cd koda
pnpm install
cp .env.example .env
docker compose up -d
pnpm --filter api prisma migrate dev
pnpm dev
```

Variáveis do `.env`:

```env
DATABASE_URL=postgresql://koda:koda@localhost:5432/koda
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
SESSION_SECRET=
WEB_URL=http://localhost:5173
```

## Testes e CI/CD

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm test:e2e
```

A cada Pull Request, o GitHub Actions executa lint, checagem de tipos, testes e build. O merge na `main` só é liberado com tudo aprovado (via proteção de branch). O deploy automático entra em uma etapa posterior.

## Roadmap

- [ ] **1. Base:** monorepo, Docker, banco e CI
- [ ] **2. Acesso:** login com GitHub e permissões
- [ ] **3. Kanban:** quadros, colunas, cards e drag and drop
- [ ] **4. Tempo real:** WebSockets e conflitos
- [ ] **5. Histórico e sprints**
- [ ] **6. Code review:** trechos e comentários por linha
- [ ] **7. Entrega:** testes ponta a ponta e deploy
