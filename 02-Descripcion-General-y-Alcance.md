# 02. Descripción General y Alcance

## Metadatos de la Documentación
- **Qué información contiene:** Propósito y delimitación de alcance funcional y técnico del sistema, junto con los actores involucrados.
- **Qué información ya tenemos:** Sistema completo con 38 HUs integradas, gestión de ítems, reparto de gastos y papelera de 30 días.
- **Qué información falta:** Migración a PostgreSQL en la nube [Fase de escalabilidad futura].
- **Qué documentar más adelante:** Integración con billeteras virtuales o pasarelas de pago.

---

## 1. Descripción del Sistema
**Repar-Tir** actúa como la plataforma central para gestionar listas de gastos compartidos en eventos sociales, compras comunitarias, asados o viajes. Toda la lógica de negocio se procesa de forma desacoplada y se expone tanto mediante contratos REST estrictos sobre HTTP como a través de su interfaz web interactiva servida en `/app`.

## 2. Objetivos Principales
- **Automatización de Cálculos:** Eliminar los errores manuales al registrar compras, calculando automáticamente subtotales ($precio \times cantidad$), el gasto total acumulado y la división exacta por cada participante.
- **Trazabilidad y Resguardo:** Evitar pérdidas accidentales de datos mediante un mecanismo de **papelera de reciclaje (soft delete)** con retención de 30 días y capacidad de restauración inmediata.
- **Aislamiento y Privacidad:** Proteger la titularidad de los recursos garantizando que ningún usuario pueda leer, modificar ni borrar listas o ítems ajenos (mitigación estricta anti-IDOR).
- **Seguridad Perimetral:** Proteger el sistema contra ataques de fuerza bruta mediante rate limiting multicapa y blindar las entradas contra inyecciones SQL, NoSQL, XSS y polución de prototipos.

## 3. Delimitación del Alcance

### 🟢 Alcance Actual (Completado)
- **Gestión de Cuentas:** Registro con Bcrypt, inicio de sesión JWT, refresh tokens rotativos y cierre de sesión con revocación de tokens.
- **Gestión de Listas y Eventos:** Creación, edición de título y cantidad de participantes, búsqueda paginada y control de estados (`BORRADOR`, `CONFIRMADA`, `ELIMINADA`).
- **Gestión de Ítems y Gastos:** Alta, edición y eliminación de ítems con precio y cantidad, reflejando en tiempo real el total y el costo por participante.
- **Papelera de Reciclaje y Ciclo de Retención:** Envío a papelera (soft delete con `deletedAt`), listado de papelera con cuenta regresiva, restauración activa y purga física definitiva de listas con más de 30 días.
- **Idempotencia y Tareas en Segundo Plano:** Deduplicación con `Idempotency-Key` y ejecución de tareas pesadas en Worker Threads notificadas por Server-Sent Events (SSE).
- **Interfaz Web Frontend:** Panel completo servido en `/app` para autenticación, gestión de listas, carga dinámica de ítems y panel de papelera.
- **Contenerización y Calidad:** Dockerfile multi-stage, Docker Compose, colección oficial de Bruno y 78 pruebas de integración automáticas en Vitest.

### 🔵 Alcance Futuro / Planificado
- Migración del motor relacional SQLite a PostgreSQL para clústeres de alta disponibilidad.
- Integración con aplicaciones móviles nativas (React Native / Flutter).

## 4. Actores del Sistema
- **Visitante / Usuario Anónimo:** Puede verificar la salud de la API (`GET /api/health`), registrarse (`POST /api/auth/register`) o iniciar sesión (`POST /api/auth/login`).
- **Usuario Autenticado:** Posee un token JWT válido y administra exclusivamente sus propias listas, participantes, ítems y papelera.
- **Administrador:** Usuario con rol `admin` con permisos para tareas de mantenimiento y auditoría.
