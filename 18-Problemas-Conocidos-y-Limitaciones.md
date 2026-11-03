# 18. Problemas Conocidos y Limitaciones

## Metadatos de la Documentación
- **Qué información contiene:** Deuda técnica identificada, cuellos de botella previstos y estado de resolución de limitaciones anteriores tras las 41 historias de usuario.
- **Qué información ya tenemos:** Análisis del código implementado y las 96 pruebas modulares en `tests/`.
- **Qué información falta:** Métricas de consumo de RAM bajo concurrencia masiva sostenida (>10.000 req/s) [Fase futura].
- **Qué documentar más adelante:** Adopción de clústeres Redis y migración a bases de datos cloud PostgreSQL.

---

## 1. Limitaciones Actuales y Deuda Técnica

### 1.1. Almacenes de Estado en Memoria Volátil
- **Componentes Afectados:** `RefreshTokenStore`, `rateLimitMap` y `rateLimitAuditLogs`.
- **Impacto:** Si la aplicación se reinicia, los refresh tokens revocados y los contadores de rate limiting se reinicializan. En despliegues distribuidos con múltiples réplicas (clustering), cada nodo maneja su propio estado en memoria.
- **Solución futura:** Migrar estos almacenes en memoria hacia una instancia centralizada y distribuida de **Redis**.

### 1.2. Motor SQLite en Producción
- **Impacto:** SQLite es óptimo para desarrollo, pruebas en CI y entornos contenerizados independientes, pero bloquea el archivo de base de datos (`dev.db`) ante escrituras altamente concurrentes.
- **Solución futura:** Reemplazar el proveedor en `prisma/schema.prisma` por **PostgreSQL** para despliegues productivos de alta concurrencia.

---

## 2. Limitaciones Anteriores Resueltas

### ✅ 2.1. Gestión de Ítems Internos y Reparto de Gastos
- **Estado anterior:** La entidad `List` administraba únicamente un título y marcas temporales, sin soporte para gastos individuales.
- **Resolución (HU32 y HU33):** Se implementó el modelo relacional `ListItem`, el conteo de personas (`participantsCount`) y el cálculo matemático automático de `totalAmount` y `amountPerPerson`.

### ✅ 2.2. Borrado Accidental e Irrecuperable
- **Estado anterior:** La eliminación ejecutaba un `hard delete` inmediato e irrecuperable en la base de datos.
- **Resolución (HU34 y HU35):** Se incorporó la papelera de reciclaje con `deletedAt` (soft delete), consulta con días restantes, restauración activa (`/restore`) y purga definitiva tras 30 días.

### ✅ 2.3. Interfaz Gráfica para Pruebas y Operación
- **Estado anterior:** Inexistencia de interfaz web, requiriendo clientes HTTP externos.
- **Resolución (HU30 y HU36):** Se implementó la interfaz gráfica interactiva en `frontend/` servida en `/app` con tema glassmorphism y conexión Server-Sent Events.

### ✅ 2.4. Cantidades Rígidas de Ítems y Falta de Unidades de Medida
- **Estado anterior:** Los ítems solo admitían cantidades enteras fijas y no contemplaban productos medidos por peso o volumen (ej. 1.5 kg de asado, 250 g de fiambre, 1.5 L de bebida).
- **Resolución (HU40):** Se migró `ListItem.quantity` a `Float continuo`, incorporando el selector de unidades (`u.`, `kg`, `g`, `L`, `ml`, `pack`, `doc.`) y cálculo proporcional de precios para gramos y mililitros ($precio \times cantidad / 1000$).

### ✅ 2.5. Vaciado Manual de Papelera y Reparto Prematuro de Gastos
- **Estado anterior:** La papelera solo se depuraba esperando 30 días, y el gasto por persona se computaba anticipadamente en listas en borrador incompleto.
- **Resolución (HU40):** Se implementó el vaciado manual inmediato (`DELETE /api/lists/trash/purge?days=0`), borrado permanente individual y el reparto de gasto condicionado al estado `CONFIRMADA`. Además, se dotó a la UI de actualización reactiva con notificaciones toast eliminando botones manuales innecesarios.

### ✅ 2.6. Autenticación Exclusivamente Clásica por Contraseña
- **Estado anterior:** Solo se permitía registro e inicio de sesión tradicional con usuario y contraseña local.
- **Resolución (HU41):** Se incorporó la autenticación federada mediante OAuth 2.0 con Google desacoplada a través de un microservicio gRPC (puerto 50051), integración de Google Identity Services en el frontend y vinculación transparente de cuentas por email.
