# Hola, soy Osel Nicolás 👋

**Español** · [English](README.en.md)

Desarrollador full stack junior en JavaScript y TypeScript, con un fuerte interés
por la inteligencia artificial aplicada al desarrollo. Después de once años como
fontanero hice la transición al desarrollo web: terminé el curso Full Stack
Developer de Deusto Formación (750 horas) y desde octubre de 2026 estoy de
prácticas como desarrollador full stack en **Ddreamers**.

Del oficio me traigo lo que creo que importa aquí: diagnosticar antes de tocar,
trabajar con método y no dar algo por terminado hasta que funciona de verdad.

## Ahora mismo

- 🍎 **Construyendo Chalkteacher**, mi proyecto principal: una app de escritorio
  que orquesta agentes de IA de programación como si fueran una clase (más
  abajo).
- 💼 **Prácticas en Ddreamers.** Desarrollo y mantenimiento de USA-LO, una web
  internacional con productos, moneda e idioma adaptados a cada país. Trabajo
  por tickets en Jira dentro de un equipo, con revisión de código y seguimiento
  de un tutor, detectando y corrigiendo incidencias junto al resto del equipo.
- 🤖 **IA en el día a día.** Uso Claude Code y Codex para desarrollar, depurar y
  documentar, y he creado skills propias que automatizan la documentación de
  tickets, pull requests y commits, sin dejar de revisar yo el código.
- ☕ **Aprendiendo Java.** Estoy con los fundamentos del lenguaje: sintaxis,
  programación orientada a objetos y colecciones.
- 🛠️ **Construyendo mi portfolio** con React y TypeScript (más abajo).

## Proyectos destacados

### Chalkteacher · Electron + React + TypeScript + SQLite

[Repositorio](https://github.com/OselkoNico/chalkteacher-orchestrator) · en desarrollo activo

Un orquestador de escritorio para agentes de IA de programación, construido
sobre la metáfora de un aula. El **profesor** (el orquestador) planifica las
tareas conmigo en un chat; los **alumnos** son los CLI oficiales de Claude Code
y Codex, que trabajan en mi ordenador con mi propia suscripción; y la
**pizarra** reparte las tareas, con una sección por IA. Nació de usar varios
agentes a la vez y querer controlarlos de verdad: qué hacen, cuánto gastan y
qué pueden tocar sin pedirme permiso.

![El aula de Chalkteacher, con el chat del profesor](https://raw.githubusercontent.com/OselkoNico/chalkteacher-orchestrator/main/docs/capturas/aula.webp)

- **El reparto lo hace el código, no un modelo.** El motor es una función pura
  `reducer(estado, acción)`: decide quién coge cada tarea, cuál espera a otra y
  cuáles se bloquean por tocar la misma zona del proyecto. Esperar no cuesta
  llamadas ni tokens.
- **Cada tarea, en su propio worktree** de git, en su rama. Mi copia de trabajo
  no se toca y dos alumnos nunca se pisan. Al terminar, la tarea pasa a
  revisión con el diff real y los tokens gastados; si la apruebo, se hace el
  commit en su rama y la fusión la decido yo.
- **Permisos que nada se salta.** Una lista negra con reglas fijas (`sudo`,
  `git push`, secretos, escribir fuera de su carpeta…) que mira también dentro
  de `&&`, `$(…)` o los scripts de `package.json`. Lo que necesita permiso
  (instalar, red, levantar un servidor) se aprueba o deniega desde la app, sin
  llenar el chat del profesor. En Claude Code lo aplica un hook `PreToolUse`;
  en Codex, su sandbox y un vigilante que corta el CLI al instante.
- **Consumo y límites por IA siempre a la vista**, leídos de lo que cada CLI ya
  guarda en el equipo, sin llamar a ningún modelo. Sin datos, dice «sin datos»
  y nunca se inventa un número.
- **Ahorro de tokens por diseño.** Preguntas como «¿cómo va?» o «aprueba T1» las
  responde código sin modelo, el profesor conserva su sesión entre mensajes y
  solo recibe un resumen corto de cada tarea, nunca el log completo del alumno.
- **Seguridad en la ventana y en el puente.** Sandbox, aislamiento de contexto,
  CSP estricta, IPC con una lista cerrada de canales validados con Zod y fuses
  de Electron que desactivan `RunAsNode` y el inspector.
- **Probado sin gastar tokens.** Tests de Vitest para el motor y el proceso
  principal, y de Playwright para la interfaz, con CLI y puente falsos que solo
  existen en los tests. GitHub Actions pasa tipos, lint, formato, `npm audit` y
  ambas suites en cada pull request.

`Electron · React 19 · TypeScript estricto · Vite · SQLite · Zod · CodeMirror 6 · Vitest · Playwright · GitHub Actions · Claude Code · Codex`

### Portfolio · React + TypeScript + Vercel

[Repositorio](https://github.com/OselkoNico/Portfolio) · en construcción

Mi web personal, con las páginas de inicio, proyectos, aptitudes y sobre mí. La
estoy construyendo con Claude Code, siguiendo una guía de arquitectura propia
(`AGENTS.md`) que fija las capas, los tamaños y lo que la IA puede y no puede
hacer sin mi aprobación.

- Arquitectura en capas: páginas que componen secciones, secciones que leen el
  contenido tipado de `data/` y primitivas de UI que no conocen el dominio.
  Añadir un proyecto es añadir una entrada de datos, no tocar componentes.
- Formulario de contacto con envío real a través de una función serverless de
  Vercel y Resend, sin exponer la clave en el navegador. La misma función de
  validación se usa en el cliente y en el servidor.
- React 19 con el React Compiler, React Router 7, Tailwind CSS 4 y diseño
  responsive con menú móvil.

`React 19 · TypeScript · Vite · Tailwind CSS 4 · React Router 7 · Vercel · Resend · oxlint`

### Gestión de proveedores · Angular + Node.js + MySQL

[Frontend](https://github.com/OselkoNico/gestion-proveedores) · [API](https://github.com/OselkoNico/Angular-NodeJS-Backend)

Aplicación completa para la gestión de un catálogo de proveedores, repartida en
dos repositorios: frontend en Angular y API REST en Express sobre MySQL. Es el
proyecto del curso que he llevado más lejos, y el que más he reescrito a medida
que aprendía. El README del frontend incluye capturas de la aplicación.

**API**

- Persistencia en MySQL con `mysql2`, pool de conexiones y consultas
  parametrizadas en todo dato de entrada. Las restricciones de integridad
  —clave primaria, índice único, `NOT NULL`— viven en la base de datos, y el
  controlador se limita a traducir el error de MySQL al código HTTP
  correspondiente.
- Autenticación con JSON Web Tokens y contraseñas hasheadas con bcrypt, y
  control de acceso por rol: cualquier usuario identificado consulta el
  catálogo, solo un administrador puede modificarlo. Se distingue el `401`
  —no sé quién eres— del `403` —sé quién eres y no te dejo—.
- Listado paginado y con búsqueda en servidor, con los parámetros de entrada
  validados y acotados para que una petición manipulada no pueda devolver la
  tabla completa.
- Pruebas con Vitest y Supertest que **no requieren MySQL en marcha**: la capa
  de datos se sustituye por un doble. Se verifica además que una petición sin
  permisos no llega a consultar la base de datos. GitHub Actions las ejecuta en
  cada push y cada pull request.

**Cliente**

- Angular 21 en modo zoneless: el estado asíncrono vive en signals, porque una
  propiedad asignada dentro de un `subscribe` ya no provoca repintado.
- Interceptor HTTP que adjunta el token a todas las peticiones y centraliza la
  expiración de sesión, más guards de sesión y de rol sobre las rutas privadas.
- Buscador con antirrebote de 300 ms: sin él, cada pulsación genera una
  petición y las respuestas pueden llegar desordenadas, dejando en pantalla un
  resultado que no corresponde al texto introducido.
- Los controles de administración no se muestran a quien no puede usarlos. Es
  una decisión de experiencia de usuario, no de seguridad: el rol vive en el
  navegador y es manipulable; quien autoriza de verdad es el servidor.

`Angular 21 · TypeScript · RxJS · Node.js · Express 5 · MySQL · JWT · bcrypt · Vitest · Supertest · GitHub Actions`

### gestion-pacientes · React + Express

Aplicación full-stack para la gestión de pacientes, con validación tanto en
servidor como en cliente.

- **Backend:** API REST con Express 5 y ES Modules. Validación de todos los
  campos (formato de DNI, código postal y teléfono), control de duplicados con
  `409 Conflict` y códigos de estado HTTP correctos en cada respuesta.
- **Frontend:** React 19 con TypeScript y Vite. Estado y operaciones CRUD
  encapsulados en un hook propio (`usePacientes`), capa de servicios con Axios
  y una clase `ApiError` para que los errores del backend lleguen tipados a la
  interfaz.
- **Tests:** 28 en total. La API se prueba con Vitest y Supertest cubriendo los
  cinco endpoints; el frontend con Testing Library, incluyendo dos tests de
  regresión sobre el bloqueo del DNI durante la edición.
- **Arquitectura:** la aplicación Express está separada de su arranque
  (`app.js` / `server.js`) para poder importarla desde los tests sin levantar un
  puerto real.

`React 19 · TypeScript · Vite · Express 5 · Vitest · Testing Library · Supertest`

### gestion-suministros-api · Node.js + MongoDB

API REST para un catálogo de artículos de suministro industrial, identificados
por SKU. Proyecto centrado en hacer bien la capa de servidor.

- Persistencia real con MongoDB y Mongoose, frente al almacenamiento en memoria
  de los proyectos anteriores.
- Manejo centralizado de errores: una clase `AppError` que lleva asociado su
  código HTTP y un middleware `errorHandler` que traduce cualquier fallo a una
  respuesta JSON coherente, en lugar de repartir `try/catch` por los
  controladores.
- Estructura por capas: rutas, controladores, modelos, middlewares y
  configuración en carpetas separadas.
- Configuración por entorno con dotenv y un `.env.example` versionado.

`Node.js · Express 5 · MongoDB · Mongoose · dotenv`

## Con qué trabajo

**Lenguajes** JavaScript (ES6+) · TypeScript · HTML5 · CSS3 · Java (aprendiendo)

**Frontend** Angular 21 (standalone components, signals, Reactive Forms, Router
con guards, HttpClient con interceptores) · React 19 (hooks propios, componentes
controlados, CSS Modules) · RxJS · Tailwind CSS · Vite · Axios · consumo de APIs
REST con manejo de estados de carga y error

**Escritorio** Electron (proceso principal, IPC seguro, sandbox y fuses) ·
Electron Forge · procesos hijo y git worktrees desde Node.js

**Backend** Node.js con ES Modules · Express 5 · diseño de APIs REST ·
autenticación con JWT y hashing con bcrypt · validación de datos de entrada con
Zod · códigos de estado HTTP · middlewares de error · CORS · funciones
serverless en Vercel

**Bases de datos** MySQL · MongoDB · Mongoose · SQLite

**Testing** Vitest · Supertest (integración de API) · React Testing Library ·
Playwright · jsdom

**IA aplicada al desarrollo** Claude Code · Codex · orquestación de varios
agentes · skills propias · prompt engineering

**Herramientas** Git y GitHub (ramas por funcionalidad, pull requests, GitHub
Actions, Dependabot) · Jira · npm · Angular CLI · ESLint/Oxlint · Prettier ·
nodemon · dotenv

## Formación

**Curso Superior Full Stack Developer — Deusto Formación · 750 horas (online) ·
febrero–septiembre 2026**

| Área | Contenidos |
| --- | --- |
| Control de versiones | Git · GitHub · GitHub Actions |
| Lenguajes | JavaScript (ECMAScript) · TypeScript |
| Maquetación | HTML5 · CSS3 · Sass con patrón 7-1 · Bootstrap · Tailwind |
| Frontend | React · React Router · Redux · Angular · RxJS y programación reactiva |
| Backend | Node.js · npm · Express · Postman |
| APIs | Diseño y consumo de APIs REST / RESTful |
| Bases de datos | MySQL · MongoDB · Mongoose · Compass |
| Testing | Jest · Vitest · Cypress |
| Herramientas y despliegue | Transpilado con Babel · Docker · Docker Compose · CI/CD |
| Buenas prácticas | Clean code · Arquitectura hexagonal |

Los proyectos de arriba los he llevado por mi cuenta más allá de los ejercicios
del temario.

Sigo formándome: ahora mismo con los fundamentos de Java y con todo lo que
aprendo en las prácticas trabajando en equipo sobre un proyecto real.

## Cómo trabajo

Estoy progresando en que mis repositorios se lean como los de un equipo, no como
los de un alumno:

- Commits con convención (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`) y
  mensajes que explican el porqué, no solo el qué.
- Una rama por funcionalidad y merge mediante pull request, también cuando
  trabajo solo.
- Integración continua en cada push y cada pull request: las pruebas y la
  compilación tienen que pasar antes de fusionar.
- Tests antes de dar algo por cerrado, incluidos casos de regresión de los
  errores que ya he cometido una vez.
- README en cada proyecto, con instalación, endpoints y las decisiones de diseño
  que no se deducen del código. En Chalkteacher, además, una hoja de ruta
  pública y las decisiones de arquitectura apuntadas en `docs/adr/`.

## Contacto

Estoy abierto a oportunidades como desarrollador full stack, sobre todo en
equipos que trabajen con IA.

- **LinkedIn:** [osel-f-nicolás-benitez](https://www.linkedin.com/in/osel-f-nicolas-benitez/)
- **Correo:** [oselfrancisco.nb@gmail.com](mailto:oselfrancisco.nb@gmail.com)
