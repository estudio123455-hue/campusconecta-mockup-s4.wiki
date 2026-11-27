# CampusConecta — Entrega Mockup Semana 4 (ISIS3710)

**Prototipo navegable en Figma:** [Ver prototipo CampusConecta en Figma](https://www.figma.com/make/4axgdxGDt6kkVYwMPb28lc/Dise%C3%B1ar-App-de-Eventos?fullscreen=1&t=cxN8poHmBJIPXzWN-1&code-node-id=0-6)

---

## 1. Motivación y Propósitos de la Aplicación Web

* **Nombre del proyecto:** CampusConecta — Plataforma Web de Gestión de Eventos, Talleres y Espacios Universitarios.
* **Motivación:** En el entorno universitario existe una amplia oferta de actividades extracurriculares, charlas académicas, talleres técnicos, eventos culturales, deportivos y espacios de networking. Sin embargo, la difusión suele estar fragmentada en carteleras físicas, correos masivos y redes sociales dispersas, lo que dificulta que los estudiantes descubran oportunidades acordes a sus intereses y que los organizadores gestionen adecuadamente los aforos y la asistencia. CampusConecta nace para centralizar la oferta de eventos del campus en una interfaz web accesible, intuitiva y bilingüe (español/inglés), reduciendo la fricción entre organizadores y asistentes.
* **Propósito General:** Diseñar y desarrollar una aplicación web centralizada que permita a la comunidad universitaria descubrir, filtrar, inscribirse y hacer seguimiento a eventos y talleres, mientras brinda a los organizadores herramientas eficientes para la publicación de actividades, gestión de cupos, control de asistencia y analítica básica.
* **Propósitos Específicos:**
  * Facilitar el descubrimiento de eventos mediante búsqueda por palabra clave y filtros combinados por categoría (*Tecnología*, *Cultura*, *Deportes*, *Talleres*, *Conferencias*, *Networking*) y rango de fechas.
  * Garantizar una experiencia de inscripción y generación de pase digital con código QR en menos de tres pasos, integrada con la vista personal de *Mi agenda*.
  * Proveer a los organizadores un modo de gestión dedicado para crear eventos, administrar inscritos y listas de espera, validar asistencia (*check-in*) y consultar métricas de participación.
  * Incorporar estándares de accesibilidad web (**WCAG 2.1 nivel AA**) e internacionalización (**i18n** en español e inglés) desde la fase de diseño de interfaz en Figma[cite: 1, 6].

---

## 2. Definición y Detalle de las 16 Funcionalidades

### Módulo 1: Exploración y Descubrimiento (Rol: Visitante / Estudiante)

* **F01 – Página Principal y Catálogo de Eventos (`Vista 01 · Explorar eventos`):** Presenta el banner institucional (*"Tu próxima experiencia empieza en el campus"*), el contador dinámico de actividades disponibles (*"6 eventos para descubrir"*) y una cuadrícula de tarjetas estandarizadas con ilustración, categoría, fecha, horario, ubicación en campus (*Auditorio Central*, *Laboratorio de Diseño*, *Plaza Universitaria*, *Aula Magna*, *Centro de Innovación*, *Complejo Deportivo*) e indicador de acceso gratuito.
* **F02 – Búsqueda por Palabra Clave y Filtro de Fechas (`Vista 01`):** Permite buscar actividades mediante la barra de entrada *"¿Qué te gustaría descubrir?"* combinada con el selector desplegable de fechas (*"Todas las fechas"*) y el botón de ejecución *"Buscar eventos"*.
* **F03 – Filtrado Rápido por Categorías y Restablecimiento (`Vista 01`):** Ofrece chips de filtrado inmediato (*Todos los eventos*, *Tecnología*, *Cultura*, *Deportes*, *Talleres*, *Conferencias*, *Networking*) junto con el botón *"Restablecer filtros"* para volver al catálogo completo en un solo clic.
* **F04 – Internacionalización de la Interfaz ES / EN (`Vistas 02, 04, 08 y 12`):** Incorpora el selector `ES | EN` en la barra de navegación superior que traduce en tiempo real las etiquetas, encabezados, botones, filtros y contenido de las pantallas principales entre español e inglés.
* **F05 – Visualización de Detalle del Evento (`Vista 03 · Detalle del evento`):** Accesible desde el enlace *"Ver evento →"* en cada tarjeta; despliega la ficha completa del evento con descripción detallada, agenda/cronograma, ubicación exacta en el campus, perfil del organizador o ponente, requisitos previos y contador de cupos disponibles[cite: 5, 6].

### Módulo 2: Participación y Gestión Personal (Rol: Estudiante Autenticado)

* **F06 – Autenticación y Perfil de Usuario Institucional (`Vistas 06 y 09`):** Gestiona el inicio de sesión y registro mediante correo institucional, mostrando el avatar del usuario (`AC`) en la cabecera y permitiendo consultar y actualizar sus datos personales e intereses académicos.
* **F07 – Inscripción y Cancelación de Asistencia (`Vistas 03 y 05`):** Permite al estudiante reservar su cupo en un evento desde la vista de detalle con modal de confirmación inmediata, validación de disponibilidad y opción de cancelar la inscripción si no puede asistir.
* **F08 – Pase Digital y Código QR de Ingreso (`Vista 05 · Inscripción y Pase QR`):** Genera automáticamente un comprobante individual tras completar la inscripción con código QR y código alfanumérico de respaldo para validar la entrada el día del evento.
* **F09 – Gestión de Eventos Guardados / Favoritos (`Vistas 01 y 07`):** Permite marcar o desmarcar eventos de interés mediante el ícono de corazón ubicado en la esquina superior derecha de cada tarjeta para consultarlos posteriormente sin ocupar un cupo de inscripción.
* **F10 – Mi Agenda Personal (`Vista 07 · Mi agenda`):** Accesible desde el enlace *"Mi agenda"* en la cabecera; centraliza en una vista dedicada todos los eventos en los que el estudiante está inscrito y sus eventos guardados, organizados cronológicamente.
* **F11 – Foro de Preguntas y Comentarios del Evento (`Vista 03`):** Habilita una sección participativa dentro del detalle de cada evento para que los estudiantes publiquen inquietudes previas a la actividad y reciban respuestas oficiales de los organizadores.
* **F12 – Centro de Notificaciones y Recordatorios (`Vista 10 · Notificaciones`):** Accesible desde el ícono de campana en la barra superior; muestra avisos sobre próximos eventos inscritos, cambios de horario o salón y liberación de cupos en lista de espera.
* **F13 – Ajustes de Accesibilidad Visual (`Vista 09 · Perfil y Accesibilidad`):** Accesible desde el ícono de accesibilidad en la barra superior; permite activar opciones de alto contraste y ajuste de escala tipográfica conforme a las pautas WCAG 2.1[cite: 5, 6].

### Módulo 3: Creación y Administración (Rol: Organizador / Administrador)

* **F14 – Creación y Publicación de Eventos (`Vista 11 · Crear evento`):** Proporciona un formulario guiado —accesible tanto desde el botón *"Modo organizador"* en la cabecera como desde el banner inferior *"¿Tienes una idea que merece un evento?"* (*"Crear un evento →"*)— para registrar título, categoría, fecha, horario, lugar, cupo máximo e ilustración.
* **F15 – Gestión de Inscritos y Lista de Espera (`Vista 13 · Inscritos y Check-in`):** Permite al organizador visualizar la tabla de estudiantes registrados en sus eventos, exportar el listado, monitorear el aforo ocupado y gestionar automáticamente los cupos liberados desde la lista de espera.
* **F16 – Control de Asistencia (Check-in) y Métricas del Evento (`Vistas 13 y 14 · Analítica`):** Ofrece herramientas para validar el ingreso de los participantes registrados mediante código QR o documento estudiantil y visualizar indicadores de participación (total de inscritos vs. asistencia efectiva y ocupación por categoría)[cite: 5, 6].

---

## 3. Análisis de Usabilidad y Accesibilidad (WCAG 2.1)

### A. Patrones de Navegación Seleccionados

* **Barra de Navegación Superior Persistente (Top Navigation Bar):** Mantiene visibles en todo momento el logotipo de CampusConecta (retorno a Inicio), enlaces principales (*Explorar eventos*, *Mi agenda*), acceso directo a *Modo organizador*, selector de idioma (`ES | EN`), controles rápidos de accesibilidad/notificaciones y avatar de perfil (`AC`). Reduce la carga cognitiva al mantener una estructura predecible en toda la aplicación.
* **Migas de Pan (Breadcrumbs):** Implementadas en vistas profundas (ej. *Explorar eventos > Tecnología > Inteligencia artificial: el futuro es ahora*) para que el usuario siempre conozca su ubicación jerárquica y pueda retroceder en un clic.
* **Tarjetas (Cards) con Jerarquía Visual Clara:** Cada evento se presenta en una tarjeta estandarizada con etiqueta de categoría, botón de favorito, ilustración temática, fecha/hora, título destacado, ubicación en campus, estado de acceso (*"Gratuito"*) y enlace de acción (*"Ver evento →"*), facilitando el escaneo visual rápido.
* **Navegación Contextual por Rol (Estudiante vs. Modo Organizador):** Permite alternar de forma clara entre las vistas de descubrimiento/agenda del estudiante y las herramientas de gestión del organizador (*crear evento*, *inscritos*, *check-in* y *analítica*) sin saturar la interfaz principal[cite: 5, 6].

### B. Lineamientos de Accesibilidad Aplicados (Criterios WCAG 2.1)

| Principio WCAG | Criterio Aplicado | Implementación en el Prototipo (CampusConecta) |
| :--- | :--- | :--- |
| **1. Perceptible** | **1.4.3 Contraste (Mínimo)** | Relación de contraste superior a 4.5:1 para texto normal (gris oscuro `#1E293B` sobre fondo blanco `#FFFFFF`) y superior a 6.5:1 en el banner principal y botones primarios (azul institucional `#1E3A8A` / `#1D4ED8` con texto blanco `#FFFFFF`). |
| **1. Perceptible** | **1.4.1 Uso del Color** | El estado de los cupos y las categorías nunca dependen únicamente del color: se acompañan de etiquetas textuales explícitas (*"Gratuito"*, *"Disponible"*, *"Últimos cupos"*, *"Agotado"*) e iconografía descriptiva. |
| **1. Perceptible** | **1.1.1 Contenido no textual** | Todas las ilustraciones de eventos y botones basados en iconos (favoritos, campana de notificaciones, accesibilidad, calendario) contemplan atributos `alt` / `aria-label` descriptivos. |
| **2. Operable** | **2.1.1 Teclado y 2.4.7 Foco Visible** | Todos los controles interactivos (buscador, chips de categoría, tarjetas, botones y selector `ES | EN`) incluyen un estado de foco visible con anillo exterior de 2px (`#2563EB`) y orden lógico de tabulación. |
| **2. Operable** | **2.5.5 Tamaño del Objetivo** | Botones (*"Buscar eventos"*, *"Crear un evento →"*), chips de filtro y enlaces de navegación cuentan con un área clicable/táctil mínima de 44x44 px y espaciado adecuado. |
| **3. Comprensible** | **3.1.1 / 3.1.2 Idioma de la Página** | Conmutador explícito de idioma (`ES | EN`) en la barra superior que actualiza de forma consistente etiquetas, navegación, fechas y mensajes del sistema. |
| **3. Comprensible** | **3.3.1 / 3.3.2 Etiquetas e Identificación de Errores** | Todos los campos en los formularios de *Inicio de Sesión* y *Creación de Evento* incluyen etiquetas superiores fijas (no dependen solo de *placeholders*) y mensajes de validación claros junto al campo. |
| **4. Robusto** | **4.1.2 Nombre, Función, Valor** | Estructura semántica estándar con encabezados jerárquicos (`H1`–`H3`), regiones de alerta y diálogos modales con gestión de foco compatibles con lectores de pantalla[cite: 5, 6]. |

### C. Decisiones de Diseño para Optimizar la Experiencia de Usuario (UX)

* **Tipografía Legible y Escala Jerárquica:** Se emplea una tipografía sans-serif moderna de alta legibilidad en pantalla con tamaño base de 16px para cuerpo de texto, 14px para metadatos de fecha/lugar, 20px–24px para títulos de sección (*"Encuentra tu próximo plan"*) y 32px para el encabezado principal, con interlineado de 1.5.
* **Prevención de Errores y Retroalimentación Inmediata:** Las acciones críticas como *Inscribirse*, *Cancelar asistencia* o *Publicar evento* incorporan diálogos de confirmación y notificaciones tipo *toast* que informan el resultado de la acción.
* **Divulgación Progresiva (Progressive Disclosure):** En la vista principal de exploración se presenta únicamente la información clave para decidir (categoría, fecha, título, lugar y costo/cupo), reservando los detalles extensos (cronograma, ponente, requisitos y foro de dudas) para la vista de detalle del evento[cite: 5, 6].

---

## 4. Prototipo Navegable en Figma (14 Vistas y Flujos)

| Vista | Nombre de la Pantalla en Figma | Idioma | Funcionalidades |
| :--- | :--- | :---: | :--- |
| **01** | Explorar eventos (Página Principal) | ES | F01, F02, F03, F09 |
| **02** | Explore Events (Internacionalización #1) | EN | F01, F02, F03, F04 |
| **03** | Detalle del evento y Foro de dudas | ES | F05, F07, F09, F11 |
| **04** | Event Detail (Internacionalización #2) | EN | F04, F05, F07 |
| **05** | Confirmación de inscripción y Pase QR | ES | F07, F08 |
| **06** | Inicio de sesión / Registro institucional | ES | F06 |
| **07** | Mi agenda y Eventos guardados | ES | F09, F10 |
| **08** | My Schedule (Internacionalización #3) | EN | F04, F09, F10 |
| **09** | Perfil de usuario y Preferencias de accesibilidad | ES | F06, F13 |
| **10** | Centro de notificaciones y recordatorios | ES | F12 |
| **11** | Modo organizador: Crear y editar evento | ES | F14 |
| **12** | Organizer Mode: Create Event (Internacionalización #4) | EN | F04, F14 |
| **13** | Modo organizador: Gestión de inscritos y Check-in | ES | F15, F16 |
| **14** | Modo organizador: Analítica y métricas de participación | ES | F16[cite: 5, 6] |