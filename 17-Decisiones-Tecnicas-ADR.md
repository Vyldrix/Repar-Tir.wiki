# 17. Decisiones Técnicas (ADR)

## Metadatos de la Documentación
- **Qué información contiene:** Registro formal de decisiones de arquitectura y diseño (ADRs) fundamentadas en el código fuente.
- **Qué información ya tenemos:** Evidencias técnicas en `package.json`, esquemas de base de datos, configuraciones y código fuente.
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
