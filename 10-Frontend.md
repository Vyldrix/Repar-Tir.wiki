# 10. Frontend

## Metadatos de la Documentación
- **Qué información contiene:** Arquitectura, interfaz gráfica, características visuales y directivas de consumo de la API de Repar-Tir.
- **Qué información ya tenemos:** Implementación completa en la carpeta `frontend/` servida en `/app` vía Express (HU30 y HU36).
- **Qué información falta:** Aplicación móvil en React Native o Flutter [Fase futura].
- **Qué documentar más adelante:** PWA (Progressive Web App) y soporte offline.

---

## 1. Estado Actual
- 🟢 **Estado:** **IMPLEMENTADO Y OPERATIVO**
- La interfaz web se encuentra alojada en la carpeta `frontend/` del repositorio y es servida de forma estática y desacoplada mediante la ruta `/app` (y `/`) de Express:
  - `frontend/index.html`: Estructura HTML5 semántica.
  - `frontend/styles.css`: Sistema de diseño moderno en modo oscuro con variables CSS, animaciones y diseño responsivo.
  - `frontend/app.js`: Lógica cliente en JavaScript nativo moderno (ES Modules) para consumo de API, streaming SSE y reactividad.

---

## 2. Características de la Interfaz Web

### 🔐 1. Panel de Autenticación y Sesión
- Alternador de pestañas para **Iniciar Sesión** o **Registrarse**.
- Manejo seguro de credenciales: almacenamiento de `accessToken` y `refreshToken` en `localStorage`.
- Botón de cierre de sesión con revocación explícita mediante `POST /api/auth/logout`.

### ➕ 2. Creación con Reparto de Gastos e Idempotencia
- Campo para definir el título de la lista/evento.
- Campo numérico para **Cantidad de Personas a Repartir** (`participantsCount >= 1`).
- Generador automático de claves `Idempotency-Key` para probar deduplicación operativa.

### 📊 3. Panel de Listas y Cuadro Financiero en Vivo
- Tarjetas con títulos, estados (`BORRADOR`, `CONFIRMADA`, `ELIMINADA`) y botón de transición de estado.
- **Cuadro financiero interactivo:**
  - **Total Gastos:** Sumatoria automática en tiempo real de todos los ítems.
  - **Personas:** Cantidad de participantes asignados.
  - **Gasto por Persona:** Monto exacto calculado por participante destacado visualmente.
- **Tabla de ítems subordinados:** Muestra cada ítem con su precio, cantidad y subtotal, con botón para eliminar ítem individual (`✖`).
- **Formulario rápido de nuevo ítem:** Permite añadir ítems al instante dentro de cada tarjeta sin recargar la página.

### 🗑️ 4. Pestaña de Papelera de Reciclaje (Soft Delete)
- Pestañas superiores para alternar entre **📋 Listas Activas** y **🗑️ Papelera de Reciclaje** (con badge dinámico del total de elementos).
- En cada elemento en papelera se visualiza:
  - Fecha en que fue enviado a la papelera.
  - Badge con la **cuenta regresiva de días restantes** antes de la purga definitiva (30 días).
  - Resumen del total y costo por persona.
  - Botón **"♻️ Restaurar Lista"** para devolverla a la vista activa en tiempo real.
- Botón **"🧹 Purgar Expiradas (+30d)"** para ejecutar la depuración manual de listas antiguas.

### 📡 5. Consola y Monitor SSE en Tiempo Real
- Monitor HTTP que registra las peticiones y códigos de estado retornados por la API.
- Listener de Server-Sent Events (`EventSource`) que recibe las notificaciones de finalización de tareas pesadas del Worker Thread.
