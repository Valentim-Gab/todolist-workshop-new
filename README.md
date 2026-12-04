<div align="center">

# Todolist Workshop

Português | [English](README.en.md)

Lista de tarefas Full Stack criada a partir do workshop de **Vue.js 3 e Quasar Framework** que eu ministrei. O projeto foi totalmente reescrito por questões legais e ganhou uma API própria em NestJS, autenticação com JWT e deploy com Docker.

![Vue](https://img.shields.io/badge/Vue_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![Quasar](https://img.shields.io/badge/Quasar-1976D2?style=for-the-badge&logo=quasar&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

## Sobre o projeto

O workshop original mostrava como construir uma aplicação com Vue 3 e Quasar. Esta versão leva a mesma ideia a um projeto completo: um frontend em Quasar que consome uma API REST em NestJS, com usuários, papéis, sessão renovada automaticamente e banco PostgreSQL, tudo empacotado com Docker Compose e publicado em uma VM Ubuntu na Oracle Cloud.

Cada usuário vê e gerencia apenas as próprias tarefas.

**Demonstração:** [todolist.valentim.software](https://todolist.valentim.software) (login `convidado`, senha `convidadosenha`).

## Funcionalidades

- Login com usuário e senha e logout.
- Adicionar, editar e remover tarefas, com edição em um modal reutilizável.
- Tarefas sempre vinculadas ao usuário autenticado.
- Renovação automática da sessão: o interceptor do Axios detecta `401`, chama `/refresh` e repete a requisição.
- Notificações de sucesso e erro com o plugin `Notify` do Quasar.
- Estrutura de internacionalização com vue-i18n (pt-BR, en-US e es-ES) e helpers de tema e idioma.
- Na API, gestão de usuários com papéis `User` e `Admin`, troca de senha e exclusão da própria conta.

## Arquitetura

```mermaid
flowchart LR
    User["Usuário"] --> Web["todo-list-web<br/>Quasar + Vue 3"]
    Web -- "Axios + JWT / refresh" --> API["todolist-workshop-api<br/>NestJS"]
    API --> DB[("PostgreSQL<br/>Prisma")]

    subgraph VM["Oracle Cloud (VM Ubuntu) - Docker Compose"]
        Web
        API
        DB
    end
```

## Tecnologias

### Frontend (todo-list-web)

| Tecnologia | Para quê |
|---|---|
| Vue 3 + TypeScript | Componentes com Composition API |
| Quasar Framework 2 (Vite) | Layout, componentes (`q-page`, `q-card`, `q-form`, `q-btn`), Dark mode e Notify |
| Tailwind CSS + tailwind-variants + Sass | Estilização, variantes de componentes, temas e breakpoints |
| Pinia | Store do usuário autenticado |
| Vue Router | Rotas de login, área principal e página 404 com lazy loading |
| Axios com interceptors | Token de acesso e renovação automática da sessão |
| vue-i18n | Textos em pt-BR, en-US e es-ES |
| ESLint, Prettier, vue-tsc | Qualidade e checagem de tipos |

### Backend (todolist-workshop-api)

| Tecnologia | Para quê |
|---|---|
| NestJS 10 | Módulos, controllers, guards, pipes e decorators |
| Prisma + PostgreSQL | Modelos `users` e `todolist` |
| Passport (local e JWT) + @nestjs/jwt | Login, token de acesso (30 min) e refresh token (7 dias) |
| bcrypt | Hash de senhas |
| class-validator + class-transformer | Validação dos DTOs |
| Bruno | Coleção de requisições (`tl-bruno/`) para Auth, Todolist e User |
| Jest + Supertest | Estrutura de testes |

### Infraestrutura

| Tecnologia | Para quê |
|---|---|
| Docker + Docker Compose | Frontend, API e banco em uma rede própria |
| Oracle Cloud (VM Ubuntu) | Hospedagem |

## Destaques técnicos

**Tarefas isoladas por usuário.** Os endpoints de `todolist` não recebem o id do usuário pela URL: um decorator `@ReqUser()` lê o usuário do token, e o serviço filtra e grava as tarefas sempre com esse id.

**Papéis com guards.** `JwtAuthGuard` e `RolesGuard` com o decorator `@Roles()` protegem as rotas. Listar, criar e remover usuários é exclusivo de `Admin`; tarefas e dados da própria conta (`@me`) ficam disponíveis para `User` e `Admin`.

**Sessão com dois tokens.** O login devolve um token de acesso curto e um refresh token longo. No frontend, o interceptor do Axios evita loops ao ignorar falhas da própria rota de refresh e repete a requisição original assim que a sessão é renovada.

**Frontend organizado em camadas.** Componentes globais reutilizáveis (`ButtonPrimary`, `InputPrimary`, `CardMain`, `ModalGenerico`), serviços por recurso, store, helpers, validadores e tipos separados em pastas próprias.

## Estrutura do projeto

```
todolist-workshop-new/
├── todo-list-web/              # frontend Quasar
│   └── src/
│       ├── pages/              # TheLogin, IndexPage, ErrorNotFound
│       ├── components/         # Global (botão, input, card, modal) e Main (header, footer)
│       ├── services/           # Auth, User, Todo e interceptor do Axios
│       ├── stores/             # Pinia
│       ├── i18n/               # pt-BR, en-US, es-ES
│       └── helpers/            # tema, idioma e validadores
├── todolist-workshop-api/      # API NestJS
│   ├── prisma/                 # schema
│   ├── db/                     # migrations.sql
│   ├── tl-bruno/               # coleção do Bruno
│   └── src/
│       ├── routers/            # user, todolist
│       ├── security/           # auth, guards, estratégias
│       └── decorators/
├── docker-compose.yaml
└── .env.template
```

## Como executar

### Com Docker

1. Copie `.env.template` para `.env` e preencha as variáveis.
2. Suba os serviços:

```bash
docker compose up -d --build
```

| Serviço | Porta |
|---|---|
| todo-list-web | 9001 |
| todolist-workshop-api | 3004 |
| PostgreSQL | 5437 |

### Em desenvolvimento

```bash
# API (porta 3000)
cd todolist-workshop-api
pnpm install
npx prisma generate
pnpm start:dev

# Frontend
cd todo-list-web
npm install
npm run dev
```

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
