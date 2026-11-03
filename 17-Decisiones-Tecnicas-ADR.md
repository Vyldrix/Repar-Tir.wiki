# 17. Decisiones Técnicas (ADR)

## Metadatos de la Documentación
- **Qué información contiene:** Registro formal de decisiones de arquitectura y diseño (ADRs) fundamentadas en el código fuente del proyecto tras las 41 historias de usuario.
- **Qué información ya tenemos:** Evidencias técnicas en `package.json`, esquemas de base de datos, configuraciones, contratos gRPC y código fuente.
- **Qué información falta:** Decisiones de escalamiento en la nube [Fase futura].
- **Qué documentar más adelante:** Adopción de base de datos PostgreSQL y caché Redis.

---

### ADR-01: Migración a Bcrypt para Cifrado de Contraseñas (HU11)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Se requería elevar la seguridad del hashing de contraseñas frente a ataques de fuerza bruta basados en GPU.
- **Decisión:** Implementar `bcrypt` v6 con factor de costo 10 (`BCRYPT_SALT_ROUNDS = 10`), manteniendo retrocompatibilidad en `UserModel.verifyPassword` para hashes legados de PBKDF2.

### ADR-02: Implementación de Esquema Dual de Tokens (Access + Refresh - HU13)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Reducir la ventana de exposición de los tokens JWT de acceso sin perjudicar la experiencia de usuario.
- **Decisión:** Emitir access tokens de corta duración (1 hora) y refresh tokens de larga duración (7 días), complementados por el almacén en memoria `RefreshTokenStore` para soportar revocación inmediata en `POST /api/auth/logout`.

### ADR-03: Rate Limiter Dedicado para Autenticación (HU18)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Proteger las cuentas de usuarios contra ataques de diccionario y credential stuffing.
- **Decisión:** Crear `createLoginRateLimiter` con control por IP y por identificador (5 intentos cada 15 minutos), con extensión de bloqueo ante actividad maliciosa recurrente y registro en `rateLimitAuditLogs`.

### ADR-04: Sanitización Perimetral Centralizada (HU19)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Prevenir vulnerabilidades de inyección en cualquier punto de entrada de la API.
- **Decisión:** Implementar `sanitizationMiddleware` a nivel global en `src/app.ts`, inspeccionando URL, body, query y params contra patrones de SQLi, operadores NoSQL, Null Bytes y Prototype Pollution antes de llegar a los controladores.

### ADR-05: Estandarización de Pruebas de API con Bruno (HU20, HU31, HU37)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Disponer de una colección de peticiones mantenible, colaborativa y versionable en Git sin depender de herramientas propietarias como Postman.
- **Decisión:** Crear colecciones estructuradas en `bruno/` en formato `.bru` plano con assertions (`tests`) y documentación (`docs`).

### ADR-06: Capa de Servicios y Desacoplamiento (HU22)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Desacoplar los controladores HTTP de la lógica de negocio y del acceso a datos.
- **Decisión:** Crear `ListService`, aislando las reglas de cálculo, validaciones de negocio e interacción con modelos.

### ADR-07: Idempotencia en Operaciones de Creación (HU26)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Prevenir duplicación accidental de listas ante reintentos de red o clics repetidos.
- **Decisión:** Soportar la cabecera estándar `Idempotency-Key` en `POST /api/lists`, almacenándola con restricción de unicidad compuesta `[userId, idempotencyKey]`.

### ADR-08: Tareas Pesadas en Worker Threads y SSE (HU28)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Evitar el bloqueo del hilo principal de Node.js al confirmar listas con operaciones intensivas.
- **Decisión:** Ejecutar la tarea en un hilo aislado vía `node:worker_threads` y notificar el resultado en tiempo real a través de Server-Sent Events (`text/event-stream`).

### ADR-09: Modelado Relacional de Ítems y Cálculo Automático de Prorrateo (HU32 y HU33)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Soportar la razón de ser de "Repar-Tir": repartir gastos individuales de eventos o salidas grupales.
- **Decisión:** Incorporar la entidad `ListItem` subordinada a `List` con borrado en cascada, almacenar `participantsCount` en `List` y calcular en tiempo real `totalAmount` y `amountPerPerson` redondeado a 2 decimales.

### ADR-10: Papelera de Reciclaje (Soft Delete) con Retención de 30 Días (HU34 y HU35)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Evitar pérdida accidental e irrecuperable de datos al pulsar eliminar.
- **Decisión:** Agregar `deletedAt: DateTime?` al modelo `List`. Al eliminar, la lista se marca temporalmente sin destruirse (soft delete). Las listas en papelera se excluyen de búsquedas activas, pueden restaurarse con `POST /api/lists/:id/restore` y son purgadas de forma definitiva tras 30 días mediante un proceso automático periódico.

### ADR-11: Modularización de Suites de Testing en Vitest (HU39)
- **Estado:** 🟢 Aceptado.
- **Contexto:** El archivo monolítico de pruebas `tests/app.test.ts` acumulaba más de 1.700 líneas de código, complicando la depuración individual, aumentando la lentitud al ejecutar pruebas aisladas y dificultando el trabajo en paralelo.
- **Decisión:** Descomponer la suite de integración en 8 suites modulares temáticas (`health-and-security`, `auth`, `lists`, `items`, `trash`, `grpc-auth`, `unit` y `frontend-ui`), alcanzando 96 pruebas automatizadas con tiempos de respuesta independientes de pocos segundos.

### ADR-12: Unidades de Medida Variables y Cantidades Decimales Continuas (HU40)
- **Estado:** 🟢 Aceptado.
- **Contexto:** En el registro de compras para eventos (asados, viajes), los productos habitualmente se compran en fracciones de peso o volumen (ej. 1.5 kg de asado, 250 g de fiambre, 1.5 L de gaseosa). El modelo previo solo admitía cantidades enteras (`Int`).
- **Decisión:** Migrar `ListItem.quantity` a `Float` e incorporar el campo `unit` con las unidades estándar `u.`, `kg`, `g`, `L`, `ml`, `pack` y `doc.`. Para unidades menores (`g` y `ml`), implementar fórmula proporcional de subtotal: $precio \times (cantidad / 1000)$.

### ADR-13: Reparto de Gastos Condicionado a Confirmación y Vaciado Inmediato de Papelera (HU40)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Mostrar un reparto de gasto por persona cuando la lista se encuentra aún en edición borrador generaba confusión en los usuarios. Además, la interfaz presentaba botones de recarga redundantes y no existía la opción de limpiar la papelera antes de los 30 días.
- **Decisión:** Mostrar "Pendiente" en el gasto por persona hasta que la lista transicione explícitamente a `CONFIRMADA` ("Confirmar y Repartir"). Unificar el botón de eliminación enviando directamente a la papelera, remover botones manuales de refresco dotando al frontend de actualización reactiva con toasts, e incorporar el endpoint `DELETE /api/lists/trash/purge?days=0` para vaciado manual inmediato y `?permanent=true` para eliminación física individual.

### ADR-14: Desacoplamiento de Autenticación Federada con Google OAuth 2.0 mediante gRPC (HU41)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Permitir el inicio de sesión y registro rápido con cuentas de Google mediante Google Identity Services, desacoplando la validación de tokens y el aprovisionamiento de cuentas del API Gateway central para sentar las bases de una arquitectura de microservicios de identidad.
- **Decisión:** Implementar un servicio gRPC en `src/grpc/auth.grpc.ts` basado en el contrato Protocol Buffers `src/proto/auth.proto` (puerto `50051`). El servidor Express invoca al microservicio vía RPC sobre HTTP/2. El servicio valida el token ID mediante `google-auth-library` e implementa auto-vinculación por email si la cuenta ya existía previamente en el sistema.
