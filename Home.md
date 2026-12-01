# CampusConecta — Plataforma Web Full-Stack de Gestión de Eventos, Talleres y Espacios Universitarios

## Información de Entrega y Autoría
* **Autor:** Emile Bottagisio
* **Código estudiantil:** 202223504
* **Curso:** ISIS3710
* **Proyecto:** CampusConecta (*"Tu campus. Más conectado."*)
* **Repositorio Frontend (Next.js 16):** https://github.com/estudio123455-hue/campusconecta-mockup-s4
* **Repositorio Backend (NestJS v12):** https://github.com/estudio123455-hue/CampusConectaV.2Backend

---

## 1. Motivación y Propósitos de la Aplicación Web
En el entorno universitario existe una amplia oferta de actividades extracurriculares, charlas académicas, talleres técnicos, eventos culturales, deportivos y espacios de networking. Sin embargo, la difusión suele estar fragmentada en carteleras físicas, correos masivos y redes sociales dispersas, lo que dificulta que los estudiantes descubran oportunidades acordes a sus intereses y que los organizadores gestionen adecuadamente los aforos y la asistencia. **CampusConecta** centraliza la oferta de eventos del campus en una plataforma full-stack segura, accesible (**WCAG 2.1 AA**) y bilingüe (**ES | EN**), reduciendo la fricción entre organizadores y asistentes.

### Propósito General
Diseñar y desarrollar una aplicación web full-stack que permita a la comunidad universitaria descubrir, filtrar, inscribirse y hacer seguimiento a eventos y talleres, mientras brinda a los organizadores herramientas eficientes para la publicación de actividades, gestión de cupos, control de asistencia (check-in) y analítica básica.

### Propósitos Específicos
* Facilitar el descubrimiento de eventos mediante búsqueda por palabra clave y filtros combinados por categoría (*Tecnología*, *Cultura*, *Deportes*, *Talleres*, *Conferencias*, *Networking*) y fecha.
* Garantizar una experiencia de inscripción, generación de pase digital con código QR escaneable hacia la vista aislada del ticket (`/pase/[id]/ticket`) y seguimiento en la vista personal de **Mi agenda**.
* Proveer un backend modular y seguro en **NestJS v12 + PostgreSQL 16 + Docker** con autenticación JWT, autorización RBAC, validación estricta de contratos y documentación viva en Swagger.
* Incorporar estándares de accesibilidad web (**WCAG 2.1 AA**) e internacionalización (**ES | EN**) en toda la plataforma.

---

## 2. Arquitectura Full-Stack y Despliegue

### Frontend (`campusconecta-mockup-s4` · `http://localhost:3000`)
* **Stack:** Next.js 16.4 (App Router, Turbopack, `cacheComponents`), React 19, TypeScript 5, Tailwind CSS 4, `lucide-react` y `qrcode.react`.
* **Consumo de API y Sesión:** Cliente centralizado en `src/lib/backendClient.ts` conectado a `NEXT_PUBLIC_BACKEND_URL=http://localhost:3001`, guardando el JWT en `localStorage` (`cc_token`) y enviando `Authorization: Bearer <token>` en rutas protegidas.
* **Cero Datos Falsos Precargados:** El sistema inicia sin eventos, preguntas, asistentes ni notificaciones ficticias; toda actividad pertenece a cuentas registradas y autenticadas.

### Backend (`CampusConectaV.2Backend` · `http://localhost:3001`)
* **Framework y Lenguaje:** NestJS v12 con TypeScript (ESM) y Express, estructurado en módulos por dominio (`src/`), separando controladores, servicios, DTOs, guards y entidades:
  * **`users`:** registro (`POST /users/register`) con contraseña hasheada con `bcrypt` (10 rounds) y respuesta controlada (`UserResponseDto`, sin exponer `password`); perfil autenticado (`GET /users/profile`).
  * **`auth`:** inicio de sesión (`POST /auth/login`) que emite un JWT firmado con `@nestjs/jwt`, `JwtAuthGuard` (valida `Authorization: Bearer <token>`) y autorización RBAC (`RolesGuard` + `@Roles('admin')`).
  * **`events`:** consulta (`GET /events`) y creación protegida (`POST /events`) asociando automáticamente `organizerId` desde el JWT.
  * **`state`:** consulta (`GET /state`) y actualización transaccional (`PUT /state`, protegida con `JwtAuthGuard` + `RolesGuard('admin')`).
* **Seguridad y Validación:** `ValidationPipe` global (`whitelist`, `forbidNonWhitelisted`, `transform`) con `class-validator` (`@IsEmail`, `@IsISO8601`, `@MinLength`, `@MaxLength`), `helmet`, `@nestjs/throttler` (rate limiting), `JWT_SECRET` obligatorio (`getOrThrow`) y CORS restringido a `http://localhost:3000`.
* **Documentación API:** Swagger / OpenAPI en `http://localhost:3001/docs` con soporte **Bearer Auth** y esquemas de DTOs.

### Base de Datos y Contenerización con Docker
* **Motor:** PostgreSQL 16 (`postgres:16-alpine`) corriendo en Docker (`campus_db_copia`), expuesto en `localhost:5433` (puerto interno `5432` dentro de la red de Docker), con volumen persistente (`postgres_data_copia`) y base de datos `campus_conecta`.
* **ORM:** TypeORM (`@nestjs/typeorm` + driver `pg`) con `TypeOrmModule.forRootAsync`, `DATABASE_URL` obligatoria, `autoLoadEntities: true` y `synchronize` desactivado en producción.
* **Entidades y Relaciones:**
  * `users` (`id` UUID, `name`, `email` único, `password` con `select: false`, `role`, `createdAt`, `updatedAt`).
  * `events` (`id` UUID, `title`, `description`, `location`, `date`, `organizerId` UUID con FK `ManyToOne` hacia `users` y `onDelete: 'CASCADE'`, `createdAt`).
* **Despliegue:** `Dockerfile` multi-stage sobre `node:22-slim` (`npm ci --omit=dev` y usuario no-root `USER node`) + `docker-compose.yml` orquestando la API (`campus_backend_copia`, puerto `3001`) y PostgreSQL (`campus_db_copia`, con `healthcheck`).
* **Aislamiento de Entorno:** Originalmente el proyecto grupal apuntaba a Supabase; en esta entrega se aisló en PostgreSQL local con Docker y se verificó mediante **DBeaver (`localhost:5433`)** sin afectar los datos del equipo.

---

## 3. Historias de Usuario (HU) del Backend y Funcionalidades (F01–F16)

### Historias de Usuario Cubiertas por el Backend
* **HU1 — Registro y gestión de perfil (`users`):** Como estudiante quiero registrarme con mi correo y consultar mi perfil autenticado de forma segura, sin que mi contraseña sea expuesta (`POST /users/register`, `GET /users/profile`).
* **HU2 — Inicio de sesión seguro (`auth`):** Como usuario registrado quiero autenticarme con mis credenciales y recibir un token JWT para acceder a funcionalidades privadas (`POST /auth/login`).
* **HU3 — Consulta y publicación de eventos (`events`):** Como miembro del campus quiero ver los eventos disponibles y, estando autenticado, crear nuevos eventos vinculados a mi cuenta como organizador (`GET /events`, `POST /events`).
* **HU4 — Consulta y sincronización del estado (`state`):** Como sistema/administrador quiero consultar el estado actual y sincronizar eventos de forma atómica y controlada solo por administradores (`GET /state`, `PUT /state`).

### Detalle de las 16 Funcionalidades del Frontend

#### Módulo 1: Exploración y Descubrimiento (Rol: Visitante / Estudiante)
* **F01 – Página Principal y Catálogo de Eventos (`/`):** Banner institucional, contador dinámico de eventos disponibles y cuadrícula de tarjetas estandarizadas con categoría, fecha, horario, ubicación, acceso gratuito y enlace `Ver evento →`.
* **F02 – Búsqueda por Palabra Clave y Filtro de Fechas (`/`):** Barra de búsqueda combinada con selector desplegable de fechas.
* **F03 – Filtrado Rápido por Categorías y Restablecimiento (`/`):** Chips de filtrado inmediato por categoría y botón de restablecimiento en un clic.
* **F04 – Internacionalización de la Interfaz `ES | EN`:** Selector en la barra superior que alterna en tiempo real etiquetas, encabezados, botones, filtros y contenido entre español e inglés.
* **F05 – Visualización de Detalle del Evento (`/eventos/[id]`):** Ficha completa con descripción, fecha, horario, ubicación, ponente/organizador, cupos disponibles, favoritos, inscripción/cancelación y foro de preguntas.

#### Módulo 2: Participación y Gestión Personal (Rol: Estudiante Autenticado)
* **F06 – Autenticación y Perfil de Usuario Institucional (`/login` y `/perfil`):** Inicio de sesión y registro con selector de rol (*Estudiante* / *Organizador*), avatar circular con iniciales dinámicas del usuario activo en cabecera y perfil.
* **F07 – Inscripción y Cancelación de Asistencia (`/eventos/[id]`):** Reserva o cancelación de cupo con actualización de aforo y acceso directo al pase digital.
* **F08 – Pase Digital y Código QR de Ingreso (`/pase/[id]` y `/pase/[id]/ticket`):** Comprobante con código QR real (`qrcode.react`) apuntando a `/pase/[id]/ticket` y código de respaldo (`CC-...`); la vista del ticket oculta la barra superior para una lectura limpia desde el celular.
* **F09 – Gestión de Eventos Guardados / Favoritos:** Permite marcar o desmarcar eventos de interés sin ocupar un cupo.
* **F10 – Mi Agenda Personal (`/mi-agenda`):** Centraliza eventos inscritos (con acceso rápido al QR) y eventos guardados en favoritos.
* **F11 – Foro de Preguntas del Evento (`/eventos/[id]`):** Permite a usuarios autenticados publicar preguntas vinculadas al evento.
* **F12 – Centro de Notificaciones y Recordatorios (`/notificaciones`):** Notificaciones generadas por acciones reales (publicar evento, inscribirse, guardar favorito), con filtros (*Todas* / *Sin leer*) y marcado de lectura.
* **F13 – Ajustes de Accesibilidad Visual:** Activación en vivo de alto contraste, texto ampliado e idioma conforme a WCAG 2.1 AA.

#### Módulo 3: Creación y Administración (Rol: Organizador / Administrador)
* **F14 – Creación y Publicación de Eventos (`/organizador/crear`):** Formulario protegido por sesión activa para publicar eventos vía `POST /events`.
* **F15 – Gestión de Inscritos y Lista de Espera (`/organizador/inscritos`):** Visualización de participantes registrados y aprobación desde lista de espera.
* **F16 – Control de Asistencia (Check-in) y Métricas del Evento (`/organizador/inscritos`):** Validación de ingreso en vivo (check-in) e indicadores de ocupación y tasa de asistencia.

---

## 4. Decisiones Técnicas Clave (El Por Qué)
* **NestJS v12 + TypeScript estricto:** Impone arquitectura modular por dominio e inyección de dependencias nativa, reduciendo el acoplamiento y facilitando probar servicios y guards de forma aislada.
* **PostgreSQL 16 + TypeORM:** Al modelar entidades relacionales (`users ↔ events` con claves UUID y `ON DELETE CASCADE`) y operaciones atómicas (`replaceAll` dentro de una transacción ACID), una base de datos relacional garantiza integridad referencial y consistencia.
* **Seguridad multicapa:** JWT stateless para escalar sin sesiones en memoria, `RolesGuard` para autorización RBAC, `bcrypt` + `select: false` + `UserResponseDto` para proteger contraseñas, y `ValidationPipe` + `Helmet` + `Throttler` para endurecer la capa HTTP.
* **Docker multi-stage + Compose:** Separación entre *builder* y *runner* (`npm ci --omit=dev`, usuario no-root `USER node`) para producir imágenes ligeras, seguras y reproducibles con volumen persistente y `healthcheck`.
* **Swagger + Vitest + Postman:** Garantizan contrato vivo en `/docs`, cobertura unitaria del **99.09%** y validación funcional automatizada reproducible (**10/10**).

---

## 5. Estrategia de Pruebas, Cobertura y Matriz de Trazabilidad

### Resumen de Resultados
* **Pruebas unitarias del Backend (Vitest + cobertura v8 — `npm run test:cov`):** 10 archivos de prueba cubriendo controladores, servicios, guards (`JwtAuthGuard`, `RolesGuard`) y DTOs (`CreateEventDto`, `UpdateStateDto`), con umbrales automáticos `>= 80%` en `vitest.config.ts`.
  * **Cobertura alcanzada:** **99.09% Statements**, **83.33% Branches**, **97.14% Functions** y **99.09% Lines** (`events.service.ts` y módulo `users/` al **100%**).
* **Pruebas unitarias del Frontend (`node --test` + `tsx` — `npm test`):** 2/2 pruebas aprobadas en `src/lib/__tests__/db.test.ts` + verificación TypeScript `tsc --noEmit` (0 errores).
* **Pruebas funcionales en Postman (Collection Runner):** Colección *CampusConecta API* + entorno *CampusConecta Local* con **10/10 pruebas (`pm.test`) en verde** contra Docker (casos positivos `200/201` y negativos `401/403/409`).
* **Prueba End-to-End (Frontend → Docker → PostgreSQL → DBeaver):** Registro y consumo desde `http://localhost:3000` hacia `http://localhost:3001`, verificando en DBeaver los usuarios persistidos con hash `$2b$10$...` y los eventos relacionados por `organizerId`.

### Matriz de Trazabilidad

| Endpoint | Consumo en Frontend | Seguridad y Validación (NestJS) | Casos en Postman (`10/10`) | Aserciones en Vitest (`99.09%`) | Verificación en PostgreSQL / DBeaver |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`POST /users/register`** | `registerRequest()` → `/login` | `ValidationPipe` (`whitelist`, `forbidNonWhitelisted`), `@IsEmail`, `@MinLength`, `bcrypt` (10 rounds), `UserResponseDto` | `201 Created` sin `password`; `409 Conflict` correo duplicado | `users.service` y `users.controller` (100%): hash `bcrypt`, unicidad y exclusión de `password` | Tabla `users`: UUID, `email` único, `password` con `$2b$10$...` |
| **`POST /auth/login`** | `loginRequest()` → `/login` (`cc_token`) | Verificación `bcrypt` + firma JWT (`@nestjs/jwt`, `JWT_SECRET` obligatorio) | `200/201` emite y guarda `token`; `401` contraseña incorrecta | `auth.service` y `auth.controller`: emisión JWT y rechazo `UnauthorizedException` | Consulta sobre `users` verificando hash almacenado |
| **`GET /users/profile`** | `getProfileRequest()` → `/perfil` y `Navbar` | `JwtAuthGuard` (`Authorization: Bearer <token>`) | `200 OK` perfil autenticado; `401` sin token | `JwtAuthGuard` y `users.controller`: extracción de usuario del JWT y rechazo sin `Bearer` | Lectura en `users` sin exponer `password` (`select: false`) |
| **`GET /events`** | `getEventsRequest()` → `/` y `/eventos/[id]` | `helmet` + `@nestjs/throttler` + CORS `localhost:3000` | `200 OK` listado de eventos | `events.service` (100%) y `events.controller`: retorno y mapeo de eventos | Consulta sobre tabla `events` |
| **`POST /events`** | `createEventRequest()` → `/organizador/crear` | `JwtAuthGuard` + `CreateEventDto` (`@IsISO8601`, `@MaxLength`) + `organizerId` desde JWT | `201 Created` con token; `401` sin token; `400` campos extra | `CreateEventDto`, `events.service` (100%) y `events.controller`: DTO y `organizerId` | Tabla `events`: UUID + FK `organizerId` (`ManyToOne CASCADE`) |
| **`GET /state`** | `getStateRequest()` → hidratación global | `helmet` + `@nestjs/throttler` + CORS | `200 OK` estado consolidado | `state.service` y `state.controller`: lectura consistente | Lectura consolidada desde `campus_conecta` |
| **`PUT /state`** | `updateStateRequest()` → sincronización | `JwtAuthGuard` + `RolesGuard` (`@Roles('admin')`) + `UpdateStateDto` | `200 OK` rol `admin`; `401` sin token; `403` sin rol `admin` | `RolesGuard`, `UpdateStateDto`, `state.service` y `state.controller`: RBAC y transacción ACID | Actualización transaccional persistida en volumen `postgres_data_copia` |

---

## 6. Análisis de Usabilidad y Accesibilidad (WCAG 2.1 AA)

### Patrones de Navegación Seleccionados
* **Barra de Navegación Superior Persistente:** Logo circular de **CampusConecta**, enlaces principales (*Explorar eventos*, *Mi agenda*), acceso a *Modo organizador*, selector `ES | EN`, accesibilidad, notificaciones y avatar con iniciales dinámicas (ocultándose automáticamente en `/pase/[id]/ticket`).
* **Migas de Pan (Breadcrumbs):** Presentes en la vista de detalle del evento para ubicar al usuario y volver al catálogo.
* **Tarjetas con Jerarquía Visual Clara y Divulgación Progresiva:** Información esencial en el catálogo y detalle completo, inscripción, pase QR y foro en sus vistas dedicadas.

### Lineamientos WCAG 2.1 Aplicados
* **Perceptible:** Contraste legible garantizado en textos, botones y formularios (`color-scheme: light`), modo de alto contraste opcional y atributos descriptivos en controles e íconos.
* **Operable:** Navegación completa con teclado, foco visible (`focus:ring-2`), áreas táctiles mínimas de `44px` y soporte de texto ampliado.
* **Comprensible:** Conmutador explícito `ES | EN`, etiquetas `<label>` asociadas a cada campo y mensajes de validación accesibles (`role="alert"`).
* **Robusto:** Estructura semántica con encabezados jerárquicos, roles ARIA en pestañas/alertas y compatibilidad con lectores de pantalla.

---

## 7. Posibles Mejoras Futuras (Evolución a Producción)
1. **Migraciones versionadas de TypeORM:** Reemplazar `synchronize` por migraciones controladas para evolucionar el esquema en producción sin riesgo de pérdida de datos.
2. **Refresh tokens y cierre de sesión real:** Utilizar JWTs de vida corta acompañados de *refresh tokens* en cookies `HttpOnly` para revocar sesiones comprometidas.
3. **Paginación, filtros y CRUD completo con propiedad en `events`:** Añadir paginación en `GET /events` y endpoints `PATCH`/`DELETE` validando que solo el organizador propietario (`organizerId`) o un `admin` pueda modificar o eliminar su evento.
4. **CI/CD con GitHub Actions:** Automatizar en cada Pull Request el chequeo de tipos (`tsc`), linting, cobertura mínima (`>= 85%`) y construcción de la imagen Docker.
