# CampusConecta — Plataforma Web de Gestión de Eventos, Talleres y Espacios Universitarios

## 1. Motivación y Propósitos
En el entorno universitario la oferta de actividades extracurriculares, charlas académicas, talleres técnicos, eventos culturales, deportivos y espacios de networking suele dispersarse en carteleras físicas, correos masivos y redes sociales. **CampusConecta** centraliza la oferta del campus en una interfaz web accesible, bilingüe (**ES | EN**) y conectada a un backend local persistente donde solo se muestran y gestionan publicaciones y registros reales de usuarios autenticados.

### Propósito General
Permitir a la comunidad universitaria descubrir, filtrar, inscribirse y hacer seguimiento a eventos y talleres, mientras brinda a los organizadores herramientas para publicar actividades, gestionar inscritos y listas de espera, validar asistencia (check-in) y consultar métricas básicas.

### Propósitos Específicos
* Facilitar la búsqueda por palabra clave y filtros combinados por categoría (*Tecnología*, *Cultura*, *Deportes*, *Talleres*, *Conferencias*, *Networking*) y fecha.
* Ofrecer inscripción, generación de pase digital con código QR y seguimiento cronológico en **Mi agenda**.
* Brindar un modo organizador para crear eventos, administrar inscritos/lista de espera, hacer check-in y revisar métricas de ocupación.
* Aplicar accesibilidad web (**WCAG 2.1**) e internacionalización (**ES | EN**) en toda la aplicación.

---

## 2. Arquitectura y Persistencia (Sin Datos Falsos)
* **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS y `lucide-react`.
* **Backend y Persistencia:** Route Handlers en `src/app/api/` (`GET/POST /api/events`, `POST /api/auth`, `GET/POST /api/state`) respaldados por `src/lib/db.ts` sobre `data/campusconecta.json`.
* **Política de Datos Reales:** El sistema inicia sin eventos, preguntas, asistentes ni notificaciones falsas precargadas; las publicaciones y acciones provienen de cuentas registradas y autenticadas.

---

## 3. Definición de las 16 Funcionalidades

### Módulo 1: Exploración y Descubrimiento
* **F01 – Catálogo de Eventos (`/`):** Banner institucional, contador dinámico de eventos disponibles y cuadrícula de tarjetas con categoría, fecha, horario, ubicación, acceso gratuito y enlace `Ver evento →`.
* **F02 – Búsqueda por Palabra Clave y Fecha (`/`):** Entrada de búsqueda, selector de fechas y botón de búsqueda sobre el catálogo.
* **F03 – Filtrado por Categorías y Restablecimiento (`/`):** Chips de categoría y acción para restablecer filtros en un clic.
* **F04 – Internacionalización `ES | EN`:** Conmutador en la barra superior que alterna etiquetas, encabezados y contenido entre español e inglés.
* **F05 – Detalle del Evento (`/eventos/[id]`):** Información completa del evento, ponente/organizador, ubicación, horario y cupos disponibles.

### Módulo 2: Participación y Gestión Personal
* **F06 – Autenticación y Perfil Institucional (`/login` y `/perfil`):** Registro e inicio de sesión con persistencia de sesión, rol (*Estudiante* / *Organizador*), avatar con iniciales dinámicas y consulta de datos/intereses.
* **F07 – Inscripción y Cancelación (`/eventos/[id]`):** Reserva y cancelación de cupos con actualización de aforo y vínculo al pase digital.
* **F08 – Pase Digital y Código QR (`/pase/[id]`):** Comprobante con código QR y código de respaldo para validar asistencia.
* **F09 – Eventos Guardados / Favoritos:** Marcar o desmarcar eventos desde la tarjeta o el detalle sin consumir cupo.
* **F10 – Mi Agenda Personal (`/mi-agenda`):** Vista con eventos inscritos (y acceso al QR) y eventos guardados.
* **F11 – Foro de Preguntas del Evento (`/eventos/[id]`):** Publicación de preguntas por usuarios autenticados vinculadas al evento.
* **F12 – Centro de Notificaciones (`/notificaciones`):** Avisos generados por acciones reales (inscripciones, favoritos y eventos publicados), con filtros y marcado de lectura.
* **F13 – Ajustes de Accesibilidad Visual:** Controles de alto contraste, escala tipográfica e idioma accesibles desde la cabecera y el perfil.

### Módulo 3: Creación y Administración
* **F14 – Creación y Publicación de Eventos (`/organizador/crear`):** Formulario para publicar eventos autenticados con título, categoría, fecha, horario, ubicación, cupo máximo y descripción.
* **F15 – Gestión de Inscritos y Lista de Espera (`/organizador/inscritos`):** Listado de participantes, promoción desde lista de espera y exportación CSV.
* **F16 – Control de Asistencia (Check-in) y Analítica (`/organizador/inscritos`):** Validación de ingreso en vivo e indicadores de eventos, ocupación y check-in.

---

## 4. Usabilidad y Accesibilidad (WCAG 2.1)
* **Navegación persistente y breadcrumbs:** Cabecera fija con enlaces principales, *Modo organizador*, selector `ES | EN`, accesibilidad, notificaciones y avatar del usuario, además de migas de pan en vistas profundas.
* **Contraste, foco y objetivos:** Etiquetas visibles en formularios, estados de foco (`focus:ring`), áreas interactivas amplias y ajustes de alto contraste y texto ampliado.
* **Divulgación progresiva:** Resumen en tarjetas en el catálogo y detalle completo, foro e inscripción en la ficha del evento.