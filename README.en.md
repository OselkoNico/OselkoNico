# Hi, I'm Osel Nicolás 👋

[Español](README.md) · **English**

Junior full stack developer working in JavaScript and TypeScript, with a strong
interest in AI applied to software development. After eleven years as a
plumber I moved into web development: I completed the Full Stack Developer
course at Deusto Formación (750 hours), and since October 2026 I've been a
full stack developer intern at **Ddreamers**.

From the trade I bring what I think matters here: diagnose before touching
anything, work methodically, and don't call something done until it really
works.

## Right now

- 🍎 **Chalkteacher**, my main project, is on version 1.0.1, ready to download
  and install: a Mac app that runs AI coding agents as if they were a class
  (see below).
- 💼 **Internship at Ddreamers.** Developing and maintaining USA-LO, an
  international website with products, currency and language adapted to each
  country. I work on Jira tickets as part of a team, with code review and a
  mentor's guidance, finding and fixing issues together with the rest of the
  team.
- 🤖 **AI in my daily work.** I use Claude Code and Codex to build, debug and
  document, and I've written my own skills that automate the documentation of
  tickets, pull requests and commits, while still reviewing the code myself.
- ☕ **Learning Java.** I'm working through the fundamentals: syntax,
  object-oriented programming and collections.
- 🛠️ **Building my portfolio** with React and TypeScript (see below).

## Featured projects

### Chalkteacher · Electron + React + TypeScript + SQLite

[Repository](https://github.com/OselkoNico/chalkteacher-orchestrator) · version 1.0.1 · [Download](https://github.com/OselkoNico/chalkteacher-orchestrator/releases/latest)

A Mac desktop app that runs Claude Code and Codex as if they were a class. The
**teacher** plans the tasks with me in a chat; the **students**, which are the
official CLIs running on my own subscription, do them in parallel; and nothing
reaches my code until I approve it. It was born from using several agents at
once and wanting real control over them: what they do, how much they spend and
what they can touch without asking me.

https://github.com/user-attachments/assets/abb01a61-755c-46df-8e3c-97c52e261ea1

![The Chalkteacher classroom, with the teacher's chat](https://raw.githubusercontent.com/OselkoNico/chalkteacher-orchestrator/main/docs/capturas/aula.webp)

**What it does**

- **Plan.** A teacher for each project, a blackboard with priorities and
  dependencies, an idea chest, scheduled tasks and automations.
- **Work.** Students in parallel that I can watch live, with three permission
  levels and the option of having them propose a plan before they start.
- **Review.** The diff, the tests that were really run, comments on lines, a
  second opinion from the other AI and checkpoints to go back to an earlier
  delivery. Merging, publishing and opening the PR go step by step, each with
  its own confirmation.
- **Without leaving the app.** A built-in browser to point at something and ask
  for the change, an editor, a terminal and voice dictation with local Whisper.
  The interface comes in English and Spanish.

**How it's built**

- **Code assigns the work, not a model.** The engine is a pure
  `reducer(state, action)` function: it decides who picks up each task, which
  one waits for another and which take turns because they touch the same area of
  the project. Waiting costs no calls and no tokens.
- **Every task in its own git worktree**, on its own branch, so two students
  never step on each other. Approving and merging are separate steps, and the
  merge is my decision.
- **Permissions with fixed rules.** Dangerous actions (`sudo`, `git push`,
  secrets, writing outside its folder…) are always blocked, also inside `&&`,
  `$(…)` and `package.json` scripts. In Claude Code it's enforced by a
  `PreToolUse` hook; in Codex, by its sandbox plus a watcher that kills the CLI.
- **Usage and limits per AI in view**, read from what each CLI already stores
  on the machine, without calling any model. With no data, it says so and
  doesn't make up a number.
- **Security in the window and in the bridge.** Sandbox, context isolation,
  strict CSP, IPC with a closed list of channels validated with Zod, and
  Electron fuses that disable `RunAsNode` and the inspector.
- **Tested without spending tokens.** Vitest for the engine and the main
  process, and Playwright for the interface and the packaged app, with fake
  agents. GitHub Actions runs type checks, lint, formatting, `npm audit` and the
  unit and interface tests on every pull request.

**Install and license.** It installs like a normal Mac app: the `.dmg` for Macs
with Apple silicon is in the [latest release](https://github.com/OselkoNico/chalkteacher-orchestrator/releases/latest). It's free and open
source, under the MIT License.

`Electron · React 19 · Strict TypeScript · Vite · SQLite · Zod · CodeMirror 6 · Vitest · Playwright · GitHub Actions · Claude Code · Codex`

### Portfolio · React + TypeScript + Vercel

[Repository](https://github.com/OselkoNico/Portfolio) · work in progress

My personal website, with home, projects, skills and about pages. I'm building
it with Claude Code, following my own architecture guide (`AGENTS.md`) that
sets the layers, the sizes and what the AI can and cannot do without my
approval.

- Layered architecture: pages compose sections, sections read the typed
  content in `data/`, and UI primitives know nothing about the domain. Adding a
  project means adding a data entry, not touching components.
- Contact form that really sends, through a Vercel serverless function and
  Resend, without exposing the key in the browser. The same validation
  function runs on the client and on the server.
- React 19 with the React Compiler, React Router 7, Tailwind CSS 4 and a
  responsive design with a mobile menu.

`React 19 · TypeScript · Vite · Tailwind CSS 4 · React Router 7 · Vercel · Resend · oxlint`

### Supplier management · Angular + Node.js + MySQL

[Frontend](https://github.com/OselkoNico/gestion-proveedores) · [API](https://github.com/OselkoNico/Angular-NodeJS-Backend)

A complete application for managing a supplier catalogue, split across two
repositories: an Angular frontend and an Express REST API on MySQL. It's the
course project I've taken the furthest, and the one I've rewritten the most as
I learned. The frontend README includes screenshots of the app.

**API**

- MySQL persistence with `mysql2`, a connection pool and parameterised queries
  for every input. Integrity constraints —primary key, unique index,
  `NOT NULL`— live in the database, and the controller just translates the
  MySQL error into the matching HTTP status code.
- Authentication with JSON Web Tokens and passwords hashed with bcrypt, plus
  role-based access control: any signed-in user can browse the catalogue, only
  an administrator can change it. It distinguishes `401` —I don't know who you
  are— from `403` —I know who you are and I won't let you—.
- Paginated listing with server-side search, with input parameters validated
  and bounded so a tampered request can't return the whole table.
- Tests with Vitest and Supertest that **don't need MySQL running**: the data
  layer is replaced with a test double. They also check that a request without
  permission never reaches the database. GitHub Actions runs them on every push
  and every pull request.

**Client**

- Angular 21 in zoneless mode: async state lives in signals, because a
  property assigned inside a `subscribe` no longer triggers a re-render.
- HTTP interceptor that attaches the token to every request and handles session
  expiry in one place, plus session and role guards on private routes.
- Search box with a 300 ms debounce: without it, every keystroke fires a request
  and responses can arrive out of order, leaving a result on screen that
  doesn't match the text typed.
- Admin controls are hidden from those who can't use them. That's a user
  experience decision, not a security one: the role lives in the browser and
  can be tampered with; the server is what really authorises.

`Angular 21 · TypeScript · RxJS · Node.js · Express 5 · MySQL · JWT · bcrypt · Vitest · Supertest · GitHub Actions`

### gestion-pacientes · React + Express

Full-stack application for managing patients, with validation on both the
server and the client.

- **Backend:** REST API with Express 5 and ES Modules. Validation of every
  field (Spanish ID number, postcode and phone formats), duplicate detection
  with `409 Conflict` and correct HTTP status codes in every response.
- **Frontend:** React 19 with TypeScript and Vite. State and CRUD operations
  wrapped in a custom hook (`usePacientes`), a service layer with Axios and an
  `ApiError` class so backend errors reach the UI typed.
- **Tests:** 28 in total. The API is tested with Vitest and Supertest covering
  all five endpoints; the frontend with Testing Library, including two
  regression tests on locking the ID number while editing.
- **Architecture:** the Express app is separated from its startup
  (`app.js` / `server.js`) so tests can import it without opening a real port.

`React 19 · TypeScript · Vite · Express 5 · Vitest · Testing Library · Supertest`

### gestion-suministros-api · Node.js + MongoDB

REST API for a catalogue of industrial supply items, identified by SKU. A
project focused on getting the server layer right.

- Real persistence with MongoDB and Mongoose, instead of the in-memory storage
  of my earlier projects.
- Centralised error handling: an `AppError` class that carries its HTTP status
  code and an `errorHandler` middleware that turns any failure into a
  consistent JSON response, instead of scattering `try/catch` across the
  controllers.
- Layered structure: routes, controllers, models, middlewares and
  configuration in separate folders.
- Per-environment configuration with dotenv and a versioned `.env.example`.

`Node.js · Express 5 · MongoDB · Mongoose · dotenv`

## What I work with

**Languages** JavaScript (ES6+) · TypeScript · HTML5 · CSS3 · Java (learning)

**Frontend** Angular 21 (standalone components, signals, Reactive Forms, Router
with guards, HttpClient with interceptors) · React 19 (custom hooks, controlled
components, CSS Modules) · RxJS · Tailwind CSS · Vite · Axios · consuming REST
APIs with loading and error states

**Desktop** Electron (main process, secure IPC, sandbox and fuses) ·
Electron Forge · child processes and git worktrees from Node.js

**Backend** Node.js with ES Modules · Express 5 · REST API design ·
JWT authentication and bcrypt hashing · input validation with Zod · HTTP status
codes · error middlewares · CORS · Vercel serverless functions

**Databases** MySQL · MongoDB · Mongoose · SQLite

**Testing** Vitest · Supertest (API integration) · React Testing Library ·
Playwright · jsdom

**AI applied to development** Claude Code · Codex · orchestrating multiple
agents · custom skills · prompt engineering

**Tools** Git and GitHub (feature branches, pull requests, GitHub Actions,
Dependabot) · Jira · npm · Angular CLI · ESLint/Oxlint · Prettier · nodemon ·
dotenv

## Education

**Full Stack Developer Advanced Course — Deusto Formación · 750 hours (online) ·
February–September 2026**

| Area | Content |
| --- | --- |
| Version control | Git · GitHub · GitHub Actions |
| Languages | JavaScript (ECMAScript) · TypeScript |
| Markup and styling | HTML5 · CSS3 · Sass with the 7-1 pattern · Bootstrap · Tailwind |
| Frontend | React · React Router · Redux · Angular · RxJS and reactive programming |
| Backend | Node.js · npm · Express · Postman |
| APIs | Designing and consuming REST / RESTful APIs |
| Databases | MySQL · MongoDB · Mongoose · Compass |
| Testing | Jest · Vitest · Cypress |
| Tooling and deployment | Transpiling with Babel · Docker · Docker Compose · CI/CD |
| Good practices | Clean code · Hexagonal architecture |

I've taken the projects above further on my own, beyond the course exercises.

I keep learning: right now the fundamentals of Java, and everything I pick up
during my internship working in a team on a real project.

## How I work

I'm working towards repositories that read like a team's, not a student's:

- Conventional commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`) with
  messages that explain the why, not just the what.
- One branch per feature and merging through pull requests, even when I work
  alone.
- Continuous integration on every push and pull request: tests and the build
  have to pass before merging.
- Tests before closing anything, including regression cases for mistakes I've
  already made once.
- A README in every project, with setup, endpoints and the design decisions
  that can't be inferred from the code. In Chalkteacher, also what's
  planned for later and the architecture decisions recorded in `docs/adr/`.

## Contact

I'm open to opportunities as a full stack developer, especially in teams
working with AI.

- **LinkedIn:** [osel-f-nicolás-benitez](https://www.linkedin.com/in/osel-f-nicolas-benitez/)
- **Email:** [oselfrancisco.nb@gmail.com](mailto:oselfrancisco.nb@gmail.com)
