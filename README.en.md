<div align="center">

# Todolist Workshop

[Português](README.md) | English

A Full Stack to-do list built from the **Vue.js 3 and Quasar Framework** workshop I taught. The project was fully rewritten for legal reasons and gained its own NestJS API, JWT authentication and Docker deployment.

![Vue](https://img.shields.io/badge/Vue_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![Quasar](https://img.shields.io/badge/Quasar-1976D2?style=for-the-badge&logo=quasar&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

## About

The original workshop showed how to build an app with Vue 3 and Quasar. This version takes the same idea to a complete project: a Quasar frontend consuming a NestJS REST API, with users, roles, automatic session renewal and a PostgreSQL database, all packaged with Docker Compose and deployed on an Ubuntu VM on Oracle Cloud.

Each user only sees and manages their own tasks.

**Demo:** [todolist.valentim.software](https://todolist.valentim.software) (login `convidado`, password `convidadosenha`).

## Features

- Login with username and password, and logout.
- Adding, editing and removing tasks, with editing in a reusable modal.
- Tasks always tied to the authenticated user.
- Automatic session renewal: the Axios interceptor catches `401`, calls `/refresh` and retries the request.
- Success and error notifications with Quasar's `Notify` plugin.
- Internationalization setup with vue-i18n (pt-BR, en-US and es-ES) and theme and language helpers.
- On the API, user management with `User` and `Admin` roles, password change and self account deletion.

## Architecture

```mermaid
flowchart LR
    User["User"] --> Web["todo-list-web<br/>Quasar + Vue 3"]
    Web -- "Axios + JWT / refresh" --> API["todolist-workshop-api<br/>NestJS"]
    API --> DB[("PostgreSQL<br/>Prisma")]

    subgraph VM["Oracle Cloud (Ubuntu VM) - Docker Compose"]
        Web
        API
        DB
    end
```

## Tech stack

### Frontend (todo-list-web)

| Technology | Used for |
|---|---|
| Vue 3 + TypeScript | Components with the Composition API |
| Quasar Framework 2 (Vite) | Layout, components (`q-page`, `q-card`, `q-form`, `q-btn`), Dark mode and Notify |
| Tailwind CSS + tailwind-variants + Sass | Styling, component variants, themes and breakpoints |
| Pinia | Authenticated user store |
| Vue Router | Login, main area and 404 routes with lazy loading |
| Axios with interceptors | Access token and automatic session renewal |
| vue-i18n | Texts in pt-BR, en-US and es-ES |
| ESLint, Prettier, vue-tsc | Code quality and type checking |

### Backend (todolist-workshop-api)

| Technology | Used for |
|---|---|
| NestJS 10 | Modules, controllers, guards, pipes and decorators |
| Prisma + PostgreSQL | `users` and `todolist` models |
| Passport (local and JWT) + @nestjs/jwt | Login, access token (30 min) and refresh token (7 days) |
| bcrypt | Password hashing |
| class-validator + class-transformer | DTO validation |
| Bruno | Request collection (`tl-bruno/`) for Auth, Todolist and User |
| Jest + Supertest | Test setup |

### Infrastructure

| Technology | Used for |
|---|---|
| Docker + Docker Compose | Frontend, API and database on their own network |
| Oracle Cloud (Ubuntu VM) | Hosting |

## Technical highlights

**Tasks isolated per user.** The `todolist` endpoints never take the user id from the URL: a `@ReqUser()` decorator reads the user from the token, and the service always filters and saves tasks with that id.

**Roles with guards.** `JwtAuthGuard` and `RolesGuard` with the `@Roles()` decorator protect the routes. Listing, creating and removing users is `Admin` only; tasks and the user's own account data (`@me`) are available to `User` and `Admin`.

**Two-token session.** Login returns a short-lived access token and a long-lived refresh token. On the frontend, the Axios interceptor avoids loops by ignoring failures of the refresh route itself and retries the original request as soon as the session is renewed.

**Layered frontend.** Reusable global components (`ButtonPrimary`, `InputPrimary`, `CardMain`, `ModalGenerico`), services per resource, store, helpers, validators and types, each in its own folder.

## Project structure

```
todolist-workshop-new/
├── todo-list-web/              # Quasar frontend
│   └── src/
│       ├── pages/              # TheLogin, IndexPage, ErrorNotFound
│       ├── components/         # Global (button, input, card, modal) and Main (header, footer)
│       ├── services/           # Auth, User, Todo and Axios interceptor
│       ├── stores/             # Pinia
│       ├── i18n/               # pt-BR, en-US, es-ES
│       └── helpers/            # theme, language and validators
├── todolist-workshop-api/      # NestJS API
│   ├── prisma/                 # schema
│   ├── db/                     # migrations.sql
│   ├── tl-bruno/               # Bruno collection
│   └── src/
│       ├── routers/            # user, todolist
│       ├── security/           # auth, guards, strategies
│       └── decorators/
├── docker-compose.yaml
└── .env.template
```

## Getting started

### With Docker

1. Copy `.env.template` to `.env` and fill in the variables.
2. Start the services:

```bash
docker compose up -d --build
```

| Service | Port |
|---|---|
| todo-list-web | 9001 |
| todolist-workshop-api | 3004 |
| PostgreSQL | 5437 |

### For development

```bash
# API (port 3000)
cd todolist-workshop-api
pnpm install
npx prisma generate
pnpm start:dev

# Frontend
cd todo-list-web
npm install
npm run dev
```

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
