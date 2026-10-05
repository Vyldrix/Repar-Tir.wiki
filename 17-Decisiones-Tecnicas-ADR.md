# 17. Decisiones Técnicas (ADR)

## Metadatos de la Documentación
- **Qué información contiene:** Registro formal de decisiones de arquitectura y diseño (ADRs) fundamentadas en el código fuente.
- **Qué información ya tenemos:** Evidencias técnicas en `package.json`, configuraciones y código fuente.
- **Qué información falta:** Actas formales de reuniones previas de diseño [POR DEFINIR].
- **Qué documentar más adelante:** Decisiones de escalamiento en la nube.

---

### ADR-01: Migración a Bcrypt para Cifrado de Contraseñas (HU11)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Se requería elevar la seguridad del hashing de contraseñas frente a ataques de fuerza bruta basados en GPU.
- **Decisión:** Implementar `bcrypt` v6 con factor de costo 10 (`BCRYPT_SALT_ROUNDS = 10`), manteniendo retrocompatibilidad en `UserModel.verifyPassword` para hashes legados de PBKDF2.

### ADR-02: Implementación de Esquema Dual de Tokens (Access + Refresh - HU13)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Reducir la ventana de exposición de los tokens JWT de acceso sin perjudicar la experiencia de usuario.
- **Decisión:** Emitir access tokens de corta duración (1 hora) y refresh tokens de larga duración (7 días), complementados por el almacén en memoria `RefreshTokenStore` para soportar revocación inmediata.

### ADR-03: Rate Limiter Dedicado para Autenticación (HU18)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Proteger las cuentas de usuarios contra ataques de diccionario y credential stuffing.
- **Decisión:** Crear `createLoginRateLimiter` con control por IP y por identificador (5 intentos cada 15 minutos), con extensión de bloqueo ante actividad maliciosa recurrente y registro en `rateLimitAuditLogs`.

### ADR-04: Sanitización Perimetral Centralizada (HU19)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Prevenir vulnerabilidades de inyección en cualquier punto de entrada de la API.
- **Decisión:** Implementar `sanitizationMiddleware` a nivel global en `src/app.ts`, inspeccionando URL, body, query y params contra patrones de SQLi, operadores NoSQL, Null Bytes y Prototype Pollution antes de llegar a los controladores.

### ADR-05: Estandarización de Pruebas de API con Bruno (HU20)
- **Estado:** 🟢 Aceptado.
- **Contexto:** Disponer de una colección de peticiones mantenible, colaborativa y versionable en Git sin depender de herramientas propietarias como Postman.
- **Decisión:** Crear la colección estructurada en la carpeta `bruno/` en formato `.bru`.