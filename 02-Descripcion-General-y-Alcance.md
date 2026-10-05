# 02. Descripción General y Alcance

## Metadatos de la Documentación
- **Qué información contiene:** Propósito y delimitación de alcance funcional y técnico del sistema, junto con los actores involucrados.
- **Qué información ya tenemos:** Backend completo con 20 HUs integradas.
- **Qué información falta:** Contexto de negocio exacto sobre qué tipo de elementos agrupan las listas en el producto final [POR DEFINIR].
- **Qué documentar más adelante:** Integración con pasarelas de pago o notificaciones si se incorporan en el futuro.

---

## 1. Descripción del Sistema
Repar-Tir actúa como la capa de servicios central de una solución pensada para gestionar listas de datos aisladas por usuario. Toda la lógica de negocio se procesa de forma desacoplada y se expone mediante contratos REST estrictos sobre HTTP.

## 2. Objetivos Principales
- Proteger la privacidad e integridad de los datos de los usuarios mediante criptografía robusta (Bcrypt y HMAC-SHA256).
- Garantizar que ningún usuario pueda realizar operaciones sobre recursos creados por otros (control anti-IDOR).
- Mitigar ataques de fuerza bruta y ataques automatizados mediante limitadores de tasa a nivel global y a nivel de formulario de autenticación.
- Saneamiento sistemático de las entradas para evitar la inyección de código SQL, NoSQL o HTML.

## 3. Delimitación del Alcance

### 🟢 Alcance Actual (Completado)
- Gestión de cuentas de usuario: registro, login, refresh y revocación de tokens.
- Gestión de listas: creación, edición, borrado y búsqueda paginada.
- Seguridad multicapa: sanitización de entradas, rate limiting global y específico, whitelist de CORS, cabeceras de protección y autenticación JWT con roles.
- Colección de pruebas automatizadas y manuales en Bruno (`bruno/`).

### 🔵 Alcance Futuro / Planificado
- [POR DEFINIR] Aplicación cliente frontend (web o móvil).
- [POR DEFINIR] Detalle interno de ítems de listas (`ListItem`).
- [POR DEFINIR] Migración a PostgreSQL y despliegue en la nube.

## 4. Actores del Sistema
- **Visitante / Usuario Anónimo:** Puede verificar la salud de la API (`GET /api/health`), registrarse (`POST /api/auth/register`) o iniciar sesión (`POST /api/auth/login`).
- **Usuario Autenticado:** Cuenta con un token JWT válido y posee control sobre sus propias listas.
- **Administrador:** Usuario con rol `admin` capaz de superar las restricciones del middleware `requireRole(['admin'])`.