# margin. project instructions

Shared instructions for anyone (human or AI coding agent) working in this repository.
`CLAUDE.md` imports this file, so keep the shared rules here.

## 1. What we are building

**margin.** is a full stack note taking web app built as the capstone project for the
10Pearls SHINE MERN + Node.js internship (Cohort 10).

* Tagline: **Make room for thought.**
* Visual direction: **Digital Atelier**, a premium editorial stationery and writing studio.
* Personal deadline: **25 December 2026.** Mandatory deliverables come first, polish second,
  optional features last.

### Brand

| Token | Value | Use |
| --- | --- | --- |
| Wine | `#782F40` | primary actions, margin line, links |
| Paper | `#F5F0E6` | page background |
| Olive | `#747B58` | secondary accents (use `#565C40` for small text) |
| Ink | `#292622` | body text, dark surfaces |
| Highlighter | `#FFD23F` | the one pop colour: main call to action, highlights, logo swipe. Use sparingly |

* Fonts: **Fraunces** (headings), **DM Sans** (interface and body), **Caveat** (handwritten notes in the margin).
* Logo: a handwritten wine `m` with a pen flick, a full height margin line and a yellow highlighter swipe, next to the wordmark `margin.`
* Approved design samples (landing, login, bookshelf, writing studio, logo):
  https://claude.ai/artifact/9fJezQmn8N483xJrBDLFsh

**Avoid:** generic blue and white SaaS look, glowing buttons, heavy glassmorphism, generic
typography, rows of identical cards, AI generated images. **Prefer:** original SVG illustration,
real photography, purposeful CSS animation that respects `prefers-reduced-motion`.

### Screens

1. Landing page (notebook style hero, use cases, animated "watch a page come together")
2. Sign up and log in
3. Bookshelf dashboard (shelves, recent notes, search, favourites)
4. Writing studio (rich text editor, paper styles: lined, dotted, grid, blank; templates)
5. Profile with logout (optional)

## 2. Requirements checklist

Mandatory (from the internship brief):

- [x] Sign up, log in, log out
- [x] Authentication and authorization; users only ever see their own notes
- [x] Create, read, update, delete notes
- [x] Rich text editing (headings, lists, checklists, quotes, bold, italic, underline)
- [x] PostgreSQL database with a designed schema
- [x] Pino logging: important events, errors, HTTP requests and responses, user activity
- [x] Global exception handling middleware, errors logged with Pino
- [x] Backend unit tests with Mocha and Chai (controllers, services, data access)
- [x] Frontend unit tests with Jest
- [ ] SonarQube analysis with rules for JavaScript and TypeScript (settings ready in `sonar-project.properties`; first scan still to run)
- [x] Git with feature branches, meaningful commits and pull requests

Optional, only after the mandatory list is done:

- [x] Search and filter (search, favourites, shelves)
- [ ] Export and import
- [ ] Socket.IO

## 3. Decisions already made

| Topic | Decision | Why |
| --- | --- | --- |
| Database | **PostgreSQL** via the `pg` package with plain parameterised SQL | The brief's detailed requirement says MySQL or PostgreSQL. No ORM keeps it simple and explainable |
| Language | **TypeScript** on client and server | CodeRabbit (`.coderabbit.yaml`) flags missing types as HIGH |
| Auth | JWT stored in an **httpOnly cookie**, passwords hashed with **bcrypt** | JavaScript on the page can never read the token |
| Editor | **TipTap** | Supports headings, lists, checklists and quotes out of the box |
| Note storage | TipTap JSON in a `jsonb` column plus a plain text copy for search | Never store or render raw user HTML |
| Validation | **zod** schemas on every request body and parameter | One source of truth for input rules |

Do not change these without asking Esha first.

## 4. Architecture

```
margin/
├── client/                 React + Vite + TypeScript
│   └── src/
│       ├── api/            fetch wrappers, one file per resource
│       ├── components/     reusable UI (Logo, PaperPicker, NoteRow ...)
│       ├── features/       auth/, notes/, studio/, landing/
│       ├── hooks/
│       ├── styles/         tokens.css (brand colours, fonts, spacing)
│       └── __tests__/      Jest + React Testing Library
├── server/                 Node + Express + TypeScript
│   └── src/
│       ├── config/         env loading and validation
│       ├── db/             pool, migrations/, seed
│       ├── routes/         URL to controller mapping only
│       ├── controllers/    read request, call service, send response
│       ├── services/       business rules, ownership checks
│       ├── repositories/   SQL only, nothing else
│       ├── middleware/     auth, validate, requestLogger, errorHandler
│       ├── validators/     zod schemas
│       ├── utils/          logger (Pino), AppError, asyncHandler
│       └── tests/          Mocha + Chai (+ Supertest)
├── sonar-project.properties
├── .coderabbit.yaml        keep as is
├── AGENTS.md
└── CLAUDE.md
```

Rules:

* Each layer only talks to the layer below it: route → controller → service → repository.
* SQL lives only in `repositories/`. Always use parameters (`$1`, `$2`), never string building.
* Every note query includes `user_id`. A note that belongs to someone else returns **404**, not 403,
  so we never confirm it exists.
* Configuration comes from environment variables, loaded and validated once in `config/`.
  Commit `.env.example`, never `.env`.
* Do not add a dependency unless it removes real work. Ask before adding anything large.

### Database (first version)

```sql
users (
  id            uuid primary key default gen_random_uuid(),
  name          text not null,
  email         text not null,          -- unique on lower(email), stored in lower case
  password_hash text not null,
  created_at    timestamptz not null default now()
)

notes (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid not null references users(id) on delete cascade,
  title         text not null default 'Untitled',
  content       jsonb not null,          -- TipTap document
  content_text  text not null default '', -- plain text, for search
  paper_style   text not null default 'lined'
                check (paper_style in ('lined','dotted','grid','blank')),
  shelf         text,
  is_favorite   boolean not null default false,
  created_at    timestamptz not null default now(),
  updated_at    timestamptz not null default now()
)
create unique index on users (lower(email));
create index on notes (user_id, updated_at desc);
```

### API

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| POST | `/api/auth/signup` | no | create account, set cookie |
| POST | `/api/auth/login` | no | log in, set cookie |
| POST | `/api/auth/logout` | yes | clear cookie |
| GET | `/api/auth/me` | yes | current user |
| GET | `/api/notes?search=&favorite=&shelf=` | yes | my notes |
| POST | `/api/notes` | yes | create |
| GET | `/api/notes/:id` | yes | read one of mine |
| PUT | `/api/notes/:id` | yes | update one of mine |
| DELETE | `/api/notes/:id` | yes | delete one of mine |

Error responses always look like `{ "error": { "code": "NOT_FOUND", "message": "Note not found" } }`.

## 5. Security standards

* Hash passwords with bcrypt (cost 12). Never return `password_hash`.
* JWT: short expiry (1 day), secret from `JWT_SECRET`, cookie `httpOnly`, `sameSite=lax`,
  `secure` in production.
* Validate every input with zod; reject unknown fields.
* Rate limit the login and signup routes.
* Use `helmet` and a strict CORS origin list.
* **Never log passwords, tokens, cookies or note content.** Configure Pino `redact` for
  `req.headers.authorization`, `req.headers.cookie`, `*.password`, `*.token`, `*.content`.
* Error messages to users stay generic ("Email or password is incorrect"); details go to the logs.

## 6. Logging and errors

* One Pino logger in `server/src/utils/logger.ts`; `pino-http` for request and response logs
  with a request id.
* Log user activity as events, for example `{ event: "note.created", userId, noteId }`, never the note itself.
* All async route handlers go through `asyncHandler`. Known failures throw `AppError(status, code, message)`.
* One `errorHandler` middleware at the end: logs the error with Pino, sends the standard error shape,
  hides stack traces outside development.

## 7. Testing

* Server: Mocha + Chai, Supertest for routes, c8 for coverage. Test services (with a fake repository),
  controllers and routes, and repositories against a separate `margin_test` database.
* Client: Jest + React Testing Library for components and hooks (auth forms, note list, paper picker, editor toolbar).
  Jest runs through Babel (`babel.config.cjs`) because ts-jest does not support TypeScript 7 yet.
* Must have tests for: signup and login rules, ownership (user A cannot read, edit or delete user B's note),
  validation errors, and the error handler.
* Run the tests after every meaningful change and **report the real output**. Never say something works
  without running it.
* Commands: `npm test` or `npm run coverage` from the root (runs both), or inside `server/` and `client/`.
  Coverage writes `lcov.info` files for SonarQube.

## 8. SonarQube

* `sonar-project.properties` at the root scans `client/src` and `server/src`, reads both `lcov.info` files,
  and excludes tests, build output and migrations from duplication checks.
* Use the default "Sonar way" quality profile for JavaScript and TypeScript.
* Run it with SonarCloud (free for public repos) or SonarQube Community in Docker on the laptop.
  Fix new bugs, vulnerabilities and security hotspots before merging.

## 9. Git workflow

* Remote: Esha's fork `EshaAshfaq-ITstudent/Margin.` of `10pshine-cohort-10/cohort-10-mern-19806-esha`.
* Branches: `main` (stable, release only), `develop` (integration), and short lived
  `feature/<name>`, `fix/<name>`, `docs/<name>`, `test/<name>`, `chore/<name>` branched from `develop`.
* Commit messages follow Conventional Commits: `feat(notes): add create note endpoint`.
* Every change goes through a pull request into `develop`; CodeRabbit reviews it. `develop` is merged
  into `main` only with Esha's approval.
* **Never commit directly to `main`.** Never force push shared branches.
* Keep `.coderabbit.yaml` and existing configuration unchanged unless asked.

## 10. How to work on this project

Esha builds this herself and wants to understand every part.

* Look at existing files before changing anything; never overwrite work without checking.
* Work module by module (setup, database, auth, notes API, frontend auth, bookshelf, studio,
  landing, tests, Sonar). Do not generate the whole app in one go.
* Explain important decisions in plain, simple language, without heavy jargon.
* After a change: run the tests, report the actual results, explain any error and its fix.
* Do not call a feature finished until it has been run and checked.
* Keep this file, the README and the requirements checklist up to date as things change.
