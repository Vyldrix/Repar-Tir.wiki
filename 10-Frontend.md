# 10. Frontend

## Metadatos de la Documentación
- **Qué información contiene:** Arquitectura, interfaz gráfica, características visuales y directivas de consumo de la API de Repar-Tir.
- **Qué información ya tenemos:** Implementación completa y pulida en la carpeta `frontend/` servida en `/app` vía Express (HU30, HU36 y HU40).
- **Qué información falta:** Aplicación móvil en React Native o Flutter [Fase futura].
- **Qué documentar más adelante:** PWA (Progressive Web App) y soporte offline.

---

## 1. Estado Actual
- 🟢 **Estado:** **IMPLEMENTADO, PULIDO Y OPERATIVO (HU30, HU36 y HU40)**
- La interfaz web se encuentra alojada en la carpeta `frontend/` del repositorio y es servida de forma estática y desacoplada mediante la ruta `/app` (y `/`) de Express:
  - `frontend/index.html`: Estructura HTML5 semántica con diseño oscuro (*Tailwind CSS*), contenedor de notificaciones (`#toastContainer`) y modal interactivo (`#customModal`).
  - `frontend/styles.css`: Sistema de diseño moderno en modo oscuro con *Glassmorphism*, blindaje contra fondos blancos de autocompletado del navegador y animaciones para *Toasts*.
  - `frontend/app.js`: Lógica cliente en JavaScript moderno con estados de carga, edición en modales sin `alert`/`prompt`/`confirm`, buscador reactivo, streaming SSE y limpieza automática de conexiones.

---

## 2. Características de la Interfaz Web

### 🔐 1. Panel de Autenticación y Sesión
- Alternador de pestañas para **Iniciar Sesión** o **Registrarse**.
- Botón para mostrar/ocultar contraseña y estados de carga (`setButtonLoading`) durante el envío.
- Manejo seguro de credenciales: almacenamiento de `accessToken` y `refreshToken` en `localStorage`.
- Botón de cierre de sesión con revocación explícita mediante `POST /api/auth/logout` y cierre limpio de conexiones SSE (`closeAllSseConnections`).

### ➕ 2. Creación con Reparto de Gastos e Idempotencia
- Campo para definir el título de la lista/evento.
- Controles `-` / `+` y campo numérico para **Cantidad de Personas a Repartir** (`participantsCount >= 1`).
- Generador automático de claves `Idempotency-Key` para probar deduplicación operativa con notificación diferenciada entre creación nueva (`HTTP 201`) y respuesta idempotente (`HTTP 200`).

### 📊 3. Panel de Listas, Buscador Reactivo y Modales de Edición (HU40)
- **Buscador en vivo (`#searchListsInput`):** Filtra listas activas por título con *debounce* consultando `POST /api/lists/search`.
- **Contadores dinámicos:** Badges en tiempo real tanto en **Listas Activas** (`#activeBadgeCount`) como en **Papelera de Reciclaje** (`#trashBadgeCount`).
- **Modales oscuros Glassmorphism (`#customModal`):**
  - `openEditListModal`: Permite editar el título y la cantidad de participantes de una lista (`PUT /api/lists/:id`).
  - `openEditItemModal`: Permite editar nombre, precio unitario y cantidad de cualquier ítem (`PUT /api/lists/:id/items/:itemId`).
- **Cuadro financiero interactivo:**
  - **Total Gastos:** Sumatoria automática en tiempo real de todos los ítems.
  - **Personas:** Cantidad de participantes asignados.
  - **Gasto por Persona:** Monto exacto calculado por participante destacado visualmente.

### 🔔 4. Sistema de Notificaciones Visuales (Toasts)
- Notificaciones flotantes animadas (`.toast-notification`) en la esquina superior derecha con variantes `success`, `error`, `warning` e `info` que complementan la consola técnica HTTP.

### 🗑️ 5. Pestaña de Papelera de Reciclaje (Soft Delete)
- En cada elemento en papelera se visualiza:
  - Fecha en que fue enviado a la papelera y **cuenta regresiva de días restantes** (30 días).
  - Resumen del total y costo por persona.
  - Botón **"♻️ Restaurar Lista"** para devolverla a la vista activa en tiempo real.
- Botón **"🧹 Purgar Expiradas (+30 Días)"** con estado de carga para ejecutar la depuración manual.

### 📡 6. Consola y Monitor SSE en Tiempo Real
- Monitor HTTP tipo terminal que registra las peticiones y códigos de estado retornados por la API.
- Listener de Server-Sent Events (`EventSource`) que recibe las notificaciones de finalización de tareas paralelas del Worker Thread.
