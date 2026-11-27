# CampusConecta — Plataforma Web de Gestión de Eventos, Talleres y Espacios Universitarios

## Información de Entrega y Autoría
* **Autor:** Emile Bottagisio
* **Código estudiantil:** 202223504
* **Curso:** ISIS3710
* **Proyecto:** CampusConecta
* **Fecha de entrega / actualización:** 27 de noviembre de 2026 (2026-11-27)

---

## 1. Motivación y Propósitos de la Aplicación Web
En el entorno universitario existe una amplia oferta de actividades extracurriculares, charlas académicas, talleres técnicos, eventos culturales, deportivos y espacios de networking. Sin embargo, la difusión suele estar fragmentada en carteleras físicas, correos masivos y redes sociales dispersas, lo que dificulta que los estudiantes descubran oportunidades acordes a sus intereses y que los organizadores gestionen adecuadamente los aforos y la asistencia. **CampusConecta** nace para centralizar la oferta de eventos del campus en una interfaz web accesible, intuitiva y bilingüe (**ES | EN**), reduciendo la fricción entre organizadores y asistentes.

### Propósito General
Diseñar y desarrollar una aplicación web centralizada que permita a la comunidad universitaria descubrir, filtrar, inscribirse y hacer seguimiento a eventos y talleres, mientras brinda a los organizadores herramientas eficientes para la publicación de actividades, gestión de cupos, control de asistencia (check-in) y analítica básica.

### Propósitos Específicos
* Facilitar el descubrimiento de eventos mediante búsqueda por palabra clave y filtros combinados por categoría (*Tecnología*, *Cultura*, *Deportes*, *Talleres*, *Conferencias*, *Networking*) y fecha.
* Garantizar una experiencia de inscripción, generación de pase digital con código QR escaneable hacia la vista aislada del ticket (`/pase/[id]/ticket`) y seguimiento en la vista personal de **Mi agenda**.
* Proveer a los organizadores un modo de gestión dedicado para crear eventos, administrar inscritos y listas de espera, validar asistencia (check-in) y consultar métricas de participación.
* Incorporar estándares de accesibilidad web (**WCAG 2.1**) e internacionalización (**ES | EN**) en el diseño y desarrollo de la plataforma.

---

## 2. Arquitectura Técnica y Política de Datos Reales
* **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS, `lucide-react` y `qrcode.react`.
* **Backend y Persistencia:** Route Handlers en `src/app/api/` (`GET/POST /api/events`, `POST /api/auth`, `GET/POST /api/state`) respaldados por `src/lib/db.ts` sobre `data/campusconecta.json` con respuestas sin caché (`Cache-Control: no-store`).
* **Cero Datos Falsos Precargados:** El sistema inicia sin eventos, preguntas, asistentes ni notificaciones falsas. Toda publicación, inscripción, pregunta, notificación y sesión pertenece a usuarios registrados y autenticados en la aplicación.

---

## 3. Definición y Detalle de las 16 Funcionalidades

### Módulo 1: Exploración y Descubrimiento (Rol: Visitante / Estudiante)
* **F01 – Página Principal y Catálogo de Eventos (`/`):** Banner institucional, contador dinámico de eventos disponibles y cuadrícula de tarjetas estandarizadas con categoría, fecha, horario, ubicación en campus, indicador de acceso gratuito y enlace `Ver evento →`.
* **F02 – Búsqueda por Palabra Clave y Filtro de Fechas (`/`):** Permite buscar actividades mediante la barra de entrada combinada con el selector desplegable de fechas y el botón de búsqueda.
* **F03 – Filtrado Rápido por Categorías y Restablecimiento (`/`):** Chips de filtrado inmediato por categoría junto con la opción de restablecer filtros en un solo clic.
* **F04 – Internacionalización de la Interfaz ES / EN:** Selector `ES | EN` en la barra de navegación superior que alterna en tiempo real etiquetas, encabezados, botones, filtros y contenido entre español e inglés.
* **F05 – Visualización de Detalle del Evento (`/eventos/[id]`):** Despliega la ficha completa del evento con descripción, fecha, horario, ubicación, ponente/organizador, contador de cupos disponibles, favoritos, inscripción/cancelación y foro de preguntas.

### Módulo 2: Participación y Gestión Personal (Rol: Estudiante Autenticado)
* **F06 – Autenticación y Perfil de Usuario Institucional (`/login` y `/perfil`):** Gestiona el inicio de sesión y registro de cuentas persistentes con selector de rol (*Estudiante* / *Organizador*), mostrando el avatar con las iniciales del usuario activo en la cabecera y permitiendo consultar su perfil, estadísticas e intereses académicos.
* **F07 – Inscripción y Cancelación de Asistencia (`/eventos/[id]`):** Permite reservar o cancelar cupo en un evento con validación de disponibilidad, actualización de aforo y acceso directo al pase digital.
* **F08 – Pase Digital y Código QR de Ingreso (`/pase/[id]` y `/pase/[id]/ticket`):** Genera un comprobante con código QR escaneable (codificando la URL hacia `/pase/[id]/ticket` con soporte de red local / dominio) y código alfanumérico de respaldo (`CC-...`). Al escanear o abrir el ticket se muestra de forma aislada el ticket del evento (sin barra de navegación global) con el asistente, código `202223504` y fecha `27/11/2026`.
* **F09 – Gestión de Eventos Guardados / Favoritos:** Permite marcar o desmarcar eventos de interés sin ocupar un cupo de inscripción.
* **F10 – Mi Agenda Personal (`/mi-agenda`):** Centraliza los eventos en los que el usuario está inscrito (con acceso rápido al código QR) y sus eventos guardados en favoritos.
* **F11 – Foro de Preguntas y Comentarios del Evento (`/eventos/[id]`):** Sección dentro del detalle del evento para que los usuarios autenticados publiquen preguntas reales vinculadas al evento.
* **F12 – Centro de Notificaciones y Recordatorios (`/notificaciones`):** Accesible desde el ícono de campana en la barra superior; muestra notificaciones generadas por acciones reales (inscripciones, favoritos y eventos publicados), con filtros (*Todas* / *Sin leer*) y marcado de lectura.
* **F13 – Ajustes de Accesibilidad Visual:** Accesible desde el ícono de accesibilidad en la barra superior y desde el perfil; permite activar alto contraste, ajuste de escala tipográfica e idioma conforme a WCAG 2.1.

### Módulo 3: Creación y Administración (Rol: Organizador / Administrador)
* **F14 – Creación y Publicación de Eventos (`/organizador/crear`):** Formulario guiado para publicar eventos desde cuentas autenticadas con título, categoría, fecha, horario, ubicación, cupo máximo y descripción, reflejándose en el catálogo principal.
* **F15 – Gestión de Inscritos y Lista de Espera (`/organizador/inscritos`):** Permite visualizar los participantes registrados en los eventos, promover desde lista de espera y exportar el listado en CSV.
* **F16 – Control de Asistencia (Check-in) y Métricas del Evento (`/organizador/inscritos`):** Permite validar el ingreso de asistentes en vivo (check-in) y consultar indicadores de participación y ocupación.

---

## 4. Análisis de Usabilidad y Accesibilidad (WCAG 2.1)

### Patrones de Navegación Seleccionados
* **Barra de Navegación Superior Persistente:** Mantiene visibles el logotipo de **CampusConecta**, enlaces principales (*Explorar eventos*, *Mi agenda*), acceso a *Modo organizador*, selector `ES | EN`, accesibilidad, notificaciones y avatar del usuario (ocultándose automáticamente en `/pase/[id]/ticket` para aislar la vista del ticket).
* **Migas de Pan (Breadcrumbs):** Presentes en la vista de detalle del evento para ubicar al usuario y permitir volver al catálogo con facilidad.
* **Tarjetas con Jerarquía Visual Clara:** Presentan categoría, favorito, fecha/horario, título, ubicación, estado de acceso y acción `Ver evento →`.
* **Divulgación Progresiva:** Muestran información clave en el catálogo y concentran el detalle, inscripción, pase QR y foro en las vistas correspondientes.

### Lineamientos WCAG 2.1 Aplicados
* **Perceptible:** Contraste legible en textos y botones (incluyendo modo de alto contraste opcional), etiquetas explícitas y atributos descriptivos en controles e íconos.
* **Operable:** Controles navegables con teclado, foco visible (`focus:ring`), áreas interactivas amplias y soporte de texto ampliado.
* **Comprensible:** Selector explícito de idioma `ES | EN`, etiquetas fijas asociadas a cada campo de formulario y mensajes de validación o error claros.
* **Robusto:** Estructura semántica con encabezados jerárquicos, roles de accesibilidad en pestañas/alertas y compatibilidad con lectores de pantalla.
```[cite: 1, 2, 3, 4, 5]

### Mensaje listo para tu monitor o profesor de ISIS3710

> Hola, buenas tardes. Soy Emile Bottagisio (código 202223504). Les comparto mi entrega individual de CampusConecta para ISIS3710 con fecha 27 de noviembre de 2026, debido a que fui retirado del repositorio grupal. El proyecto incluye la aplicación en Next.js con backend y persistencia local sin datos precargados falsos, autenticación/registro, notificaciones, pase con código QR escaneable hacia la vista aislada del ticket, soporte ES | EN, criterios WCAG 2.1 y documentación completa en la Wiki de mi repositorio: [URL_DE_TU_REPO_GITHUB]. Quedo atento a cualquier indicación.

### Pasos finales para publicar y subir

<Steps>
  <Step subtitle="2 min" title="Guardar la Wiki completa en GitHub">
    Ve a la pestaña **Wiki** de tu repositorio en GitHub, abre la página `Home` en modo edición, pega el bloque Markdown completo y guarda los cambios.
    *Verification:* Al abrir la pestaña **Wiki**, aparecen tu nombre, código `202223504`, fecha `27 de noviembre de 2026` y las cuatro secciones completas[cite: 1, 2, 3, 4, 5].
  </Step>
  <Step subtitle="2 min" title="Subir el código a la rama main de GitHub">
    Ejecuta los comandos de Git en tu carpeta `campusconecta` para dejar el repositorio sincronizado con tu última versión local.
    *Verification:* `git status` muestra el árbol sin cambios pendientes y el commit queda visible en GitHub.
  </Step>
  <Step subtitle="1 min" title="Enviar el mensaje con el enlace de tu repositorio">
    Reemplaza `[URL_DE_TU_REPO_GITHUB]` por el enlace de tu repositorio de GitHub y envíalo a tu monitor o profesor de ISIS3710.
    *Verification:* El mensaje contiene tu código `202223504`, la fecha `27 de noviembre de 2026` y el enlace directo a tu repositorio y Wiki.
  </Step>
</Steps>

```powershell
cd C:\Users\Pavilion\.gemini\antigravity\scratch\campusconecta
git add .
git commit -m "feat: complete CampusConecta app and wiki (202223504, 2026-11-27)"
git push -u origin main