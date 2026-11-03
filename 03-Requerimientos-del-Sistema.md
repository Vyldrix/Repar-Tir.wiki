# 03. Requerimientos del Sistema (RF y RNF)

## Metadatos de la Documentación
- **Qué información contiene:** Especificación formal de los Requerimientos Funcionales y No Funcionales del sistema tras la integración de las 41 historias de usuario (HU01 a HU41).
- **Qué información ya tenemos:** Código fuente validado por la suite de 96 pruebas modulares en `tests/`.
- **Qué información falta:** Métricas de carga masiva en clúster cloud (>10.000 req/s) [Fase futura].
- **Qué documentar más adelante:** Requerimientos para pasarelas de pago y billeteras virtuales.

---

## 1. Requerimientos Funcionales (RF)

| ID | Requerimiento | Estado | Código de Referencia |
| :--- | :--- | :---: | :--- |
| **RF-01** | Registro de usuarios con username, email y contraseña cifrada con Bcrypt. | 🟢 | `AuthController.register` |
| **RF-02** | Validación de unicidad de username y email en base de datos. | 🟢 | `UserModel.findByEmail`, `findByUsername` |
| **RF-03** | Inicio de sesión tradicional mediante email o username y contraseña. | 🟢 | `AuthController.login` |
| **RF-04** | Emisión simultánea de Access Token JWT y Refresh Token de larga duración. | 🟢 | `AuthController.login` |
| **RF-05** | Renovación de credenciales mediante el endpoint `/refresh`. | 🟢 | `AuthController.refresh` |
| **RF-06** | Revocación explícita y cierre de sesión seguro en lista negra. | 🟢 | `AuthController.logout`, `AuthController.revoke` |
| **RF-07** | Creación de listas vinculadas automáticamente al usuario autenticado. | 🟢 | `ListController.create` |
| **RF-08** | Definición de cantidad de personas por lista (`participantsCount >= 1`). | 🟢 | `ListService.create`, `ListService.update` |
| **RF-09** | Gestión CRUD de ítems subordinados con cantidades decimales continuas (`Float`) y unidades de medida (`u.`, `kg`, `g`, `L`, `ml`, `pack`, `doc.`). | 🟢 | `ListController.addItem`, `updateItem`, `deleteItem` |
| **RF-10** | Cálculo dinámico del gasto total con subtotales proporcionales (para `g` y `ml` dividiendo por 1000) y división equitativa por participante condicionada al estado `CONFIRMADA`. | 🟢 | `ListModel.mapToDto`, `ListService.calculateTotals` |
| **RF-11** | Papelera de reciclaje mediante soft delete unificado (`deletedAt`) al invocar `DELETE /api/lists/:id` sin flag permanente. | 🟢 | `ListService.delete`, `ListModel.moveToTrash` |
| **RF-12** | Consulta de listas en papelera informando tiempo restante de retención (30 días). | 🟢 | `GET /api/lists/trash`, `ListService.getTrash` |
| **RF-13** | Restauración de listas desde la papelera a estado activo `BORRADOR` con bloqueo estricto si fueron eliminadas definitivamente. | 🟢 | `POST /api/lists/:id/restore`, `ListService.restore` |
| **RF-14** | Purga física automática (+30 días), vaciado manual inmediato (`DELETE /api/lists/trash/purge?days=0`) y borrado individual permanente (`DELETE /api/lists/:id?permanent=true`). | 🟢 | `ListService.purgeExpiredTrash`, `ListService.deletePermanently` |
| **RF-15** | Búsqueda de listas activas por texto con soporte de paginación (`page`, `limit`). | 🟢 | `POST /api/lists/search` |
| **RF-16** | Control de ciclo de vida (`BORRADOR`, `CONFIRMADA`, `ELIMINADA`) mediante máquina de estados estricta. | 🟢 | `PATCH /api/lists/:id/status`, `ListService.updateStatus` |
| **RF-17** | Idempotencia en creación de listas mediante cabecera HTTP `Idempotency-Key`. | 🟢 | `ListService.create` |
| **RF-18** | Tarea pesada asíncrona en Worker Thread y notificación en tiempo real vía Server-Sent Events (SSE). | 🟢 | `SseService`, `GET /api/lists/:id/events` |
| **RF-19** | Interfaz web interactiva en `/app` con pestañas reactivas mutuamente excluyentes, toasts flotantes, modales oscuros y Google Identity Services. | 🟢 | `frontend/index.html`, `frontend/app.js`, `frontend/styles.css` |
| **RF-20** | Verificación pública del estado de salud de la API. | 🟢 | `GET /api/health` |
| **RF-21** | Colección oficial y parametrizada para pruebas manuales y docentes en Bruno. | 🟢 | Colección Bruno en `bruno/` |
| **RF-22** | Autenticación federada mediante Google OAuth 2.0 desacoplada vía microservicio gRPC (puerto 50051) con auto-link de cuentas. | 🟢 | `src/grpc/auth.grpc.ts`, `src/proto/auth.proto`, `POST /api/auth/google` |

---

## 2. Requerimientos No Funcionales (RNF)

| ID | Categoría | Criterio de Aceptación | Estado |
| :--- | :--- | :--- | :---: |
| **RNF-01** | **Criptografía** | Contraseñas procesadas con Bcrypt (costo 10) y soporte retrocompatible para cuentas OAuth sin hash inicial. | 🟢 |
| **RNF-02** | **Transporte Seguro** | Envío obligatorio de cabeceras HSTS (`max-age=31536000`), `nosniff`, `DENY` y CSP compatible con scripts de Google Identity Services. | 🟢 |
| **RNF-03** | **Anti-Fuerza Bruta** | Límite de 5 intentos cada 15 min en login con extensión de bloqueo ante persistencia. | 🟢 |
| **RNF-04** | **Límite General** | Control de tasa global de 100 req/min por IP. | 🟢 |
| **RNF-05** | **Sanitización** | Rechazo de patrones SQLi, NoSQLi, caracteres nulos y polución de prototipos; escape de HTML. | 🟢 |
| **RNF-06** | **Control CORS** | Admisión exclusiva de orígenes listados en whitelist. | 🟢 |
| **RNF-07** | **Aislamiento IDOR** | Verificación estricta de titularidad de listas e ítems (HTTP 403 Forbidden). | 🟢 |
| **RNF-08** | **Integridad Referencial** | Borrado en cascada (`onDelete: Cascade`) en ítems subordinados a listas y listas de usuarios. | 🟢 |
| **RNF-09** | **Contenerización** | Despliegue reproducible y aislado mediante Dockerfile multi-stage y Docker Compose. | 🟢 |
| **RNF-10** | **Desacoplamiento RPC** | Protocolo binario gRPC sobre HTTP/2 para servicios de identidad con tipado estricto en `.proto`. | 🟢 |
| **RNF-11** | **Tiempos de Respuesta** | Respuestas resueltas en latencias inferiores a 200 ms. | 🟢 |
