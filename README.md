# Continuum

> **La memoria viva de la empresa.** Plataforma de **continuidad del
> conocimiento** — un **grafo de conocimiento** + **un agente de IA por
> persona**. Menos búsqueda, más continuidad.

Continuum no es otro chatbot. Preserva el **criterio** y la **experiencia** de
cada persona — no solo sus documentos. Cuando alguien clave se va, queda un
agente que entiende y explica su trabajo, acelerando el onboarding y
sosteniendo la continuidad operativa.

**Demo:** https://continuum-nine-gules.vercel.app · Proyecto de equipo, hecho en el **FLIT Hackathon 2026** (Arequipa) y continuado después.

## La idea

Cuando alguien clave se va de la empresa, su conocimiento se va con esa persona.
Por más documentos que tengas, no se captura el contexto, el criterio ni la
experiencia. El reemplazo es **lento**, **costoso** y **dependiente** de los que
quedan.

Continuum llena ese hueco: modela **cómo trabaja realmente cada persona**, cómo
toma decisiones y cómo transmite su conocimiento a través de su agente.

### Cómo funciona

- **Grafo de conocimiento** — conecta personas, decisiones, procesos y contexto, no archivos sueltos.
- **Un agente por persona** — cada agente modela el criterio y la experiencia de quien representa.
- **Transferencia de conocimiento** — el agente entiende y explica el trabajo, acelera el onboarding y sostiene la continuidad cuando alguien sale.

### Competencia

| Categoría | Herramientas | Qué les falta |
|-----------|--------------|---------------|
| Búsqueda empresarial | Glean, M365 Copilot | No preservan criterio ni experiencia |
| Documentación | Guru, Notion, Confluence | Documentan, no modelan cómo trabaja la persona |
| Gestión de tareas | Asana, ClickUp | No capturan el conocimiento operativo |

Ninguna está pensada para **preservar y transferir el conocimiento operativo de
cada persona**. Ahí está el hueco que llena Continuum.

---

## Detalles técnicos

### Stack

Next 16 · React 19 · Elysia (`/api/v1`) · Better Auth (email + password,
organizaciones) · Drizzle ORM + Postgres (node-postgres) · Eden +
`eden-tanstack-react-query` · zod · shadcn/ui + Tailwind v4 · `motion` · LogTape ·
Vitest · Biome.

### Superficie del producto

| Ruta | Qué es |
|------|--------|
| `/` | Landing pública (marketing). Redirige a la app si hay sesión + organización. |
| `/{slug}/app/...` | App multi-tenant, scoped por organización. |
| `/{slug}/app/integrations` | Conectar/desconectar el Notion de la organización. |
| `/auth/[path]` | Sign in / sign up (Better Auth UI). |
| `/organization/[path]`, `/settings/[path]` | Gestión de organizaciones (Better Auth UI). |
| `/api/v1/*` | API Elysia. OpenAPI (Scalar) dev-only en `/api/v1/openapi`. |

### Arquitectura

Los dominios viven en `src/core/<domain>/`:

| Capa | Contiene |
|------|----------|
| `domain/` | zod `schemas.ts` + `types.ts` inferidos (única fuente de tipos) |
| `server/repository/` | acceso Drizzle (`import "server-only"` + `db` compartido), scoped por `userId` |
| `server/services/` | orquestación, devuelve `AsyncAppResult<T>`, valida ownership |
| `server/api/` | rutas Elysia `*.route.ts` + `router.ts` por dominio (el prefijo vive en el router) |
| `client/` | hooks Eden/TanStack-Query + UI shadcn |

**Wire rules:** toda respuesta usa el envelope `CommonResponse`; los 4xx
esperados son valores `err(AppErrors.x)`, no throws; las rutas autenticadas
llevan `.use(authed)` **y** `authed: true`. Un router no está vivo hasta que se
`.use()`a en `src/server/router.ts`.

### Integración con Notion

`src/core/notion/` — OAuth público (una conexión por organización, no por
usuario: el token queda en `notion_connection`, cifrado con
`TOKEN_ENCRYPTION_KEY`). Flujo:

1. `GET /api/v1/notion/{organizationId}/connect` (solo owner/admin) redirige a
   Notion. El picker de Notion es manual — ahí es donde se elige qué páginas
   compartir con la integración.
2. `GET /api/v1/notion/callback` intercambia el `code`, guarda el token y
   redirige de vuelta a `/{slug}/app/integrations`. El `state` va firmado
   (HMAC con `BETTER_AUTH_SECRET`, sin tabla de estado) en vez de pasar por
   `genericOAuth` de Better Auth, porque ese plugin liga la cuenta al usuario
   logueado — acá el token es de la organización.
3. `GET /api/v1/notion/{organizationId}/pages` lista lo compartido (refresca
   el token una vez si Notion devuelve 401).

Falta la ingesta real a un grafo de conocimiento — hoy solo trae la lista de
páginas/databases compartidas.

### Landing page

Construida nativa en el stack (React + Tailwind v4 + shadcn + `motion`), en
`src/frontend/components/landing/` — un componente enfocado por sección
(`nav`, `hero`, `problem`, `how-it-works`, `comparison`, `cta`, `footer`) +
`reveal.tsx` (fade-up en scroll, respeta `prefers-reduced-motion`). Marca azul
vía tokens en `src/app/globals.css`. Diseño en
[`docs/superpowers/specs/`](./docs/superpowers/specs/).

## Setup

Requisitos: Node.js 20+, pnpm y Postgres (el `docker-compose.yml` levanta uno con pgvector).

```bash
pnpm install
docker compose up -d      # Postgres en localhost:5434 (usuario/clave/base: continuum)
cp .env.example .env      # completa las variables de abajo
pnpm db:migrate           # aplicar migraciones
pnpm dev                  # http://localhost:3000
```

Variables obligatorias (la app no arranca ni compila sin ellas):

| Variable | Valor |
|----------|-------|
| `DATABASE_URL` | con el compose: `postgres://continuum:continuum@localhost:5434/continuum` |
| `BETTER_AUTH_SECRET` | `openssl rand -base64 32` (mínimo 32 caracteres) |
| `NEXT_PUBLIC_APP_URL` | `http://localhost:3000` |
| `GOOGLE_GENERATIVE_AI_API_KEY` | API key de Gemini ([aistudio.google.com/apikey](https://aistudio.google.com/apikey)); se usa para embeddings y extracción del grafo |

Las integraciones (Notion, Microsoft, Slack, GitHub, Linear, Plane) son opcionales; sin sus credenciales, esa integración aparece como "no configurada" y el resto sigue funcionando.

Integración con Notion (opcional — sin esto, la ruta de conectar Notion
devuelve "no configurado" y el resto de la app sigue andando igual):
`NOTION_CLIENT_ID` / `NOTION_CLIENT_SECRET` de una [Public integration](https://www.notion.so/my-integrations)
con redirect URI `<NEXT_PUBLIC_APP_URL>/api/v1/notion/callback`, y
`TOKEN_ENCRYPTION_KEY` (`openssl rand -base64 32`) para cifrar los tokens guardados.

## Scripts

`pnpm dev | build | start` · `pnpm test` (Vitest) · `pnpm check` (Biome) ·
`pnpm typecheck` · `pnpm db:generate | db:migrate | db:studio`.

## Pruebas

```bash
pnpm test         # 44 archivos de prueba (Vitest)
pnpm typecheck
```

El workflow de CI ejecuta typecheck, pruebas y build en cada PR. (`pnpm check` con Biome requiere finales de línea LF; en Windows con `autocrlf` puede reportar falsos errores de formato.)

## Equipo y mi parte

Proyecto de equipo con [Adrian Issac](https://github.com/S-kkipie) (`S-kkipie`, autor de la mayor parte del código base; en este repo aparece como `S-kippie`).

**Mi parte (Ryan Valdivia)**, según el historial de commits:

- Integraciones de ingesta de conocimiento con **GitHub, Linear y Plane**.
- Integración con **Slack** (vinculación de cuenta personal y monitoreo de canales con bot) y vinculación de mensajes de Slack/Teams con usuarios de Continuum.
- Integración con **Notion** por organización.
- Multi-organización con Better Auth (organizaciones, invitaciones y rutas por organización).
- Revisión de documentos para administradores.
- Retiro del módulo de reclutamiento de la interfaz.

## Licencia

Sin licencia definida por ahora; todos los derechos reservados por los autores.

## Más

- Convenciones para agentes/colaboradores: [`AGENTS.md`](./AGENTS.md).
- Reglas de code review: [`docs/code-review/`](./docs/code-review/).
