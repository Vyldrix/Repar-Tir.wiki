# 11. Autenticación, Autorización y Seguridad

## Metadatos de la Documentación
- **Qué información contiene:** Especificación técnica de Bcrypt, JWT, Refresh Tokens, Rate Limiting y Sanitización.
- **Qué información ya tenemos:** Código en `src/middlewares/` y `src/models/user.model.ts`.
- **Qué información falta:** Persistencia externa para revocación de tokens y rate limiting (Redis) [POR DEFINIR].
- **Qué documentar más adelante:** Certificados SSL y balanceadores de carga en la nube.

---

## 1. Cifrado con Bcrypt (HU11)
- Factor de costo: 10 salt rounds (`BCRYPT_SALT_ROUNDS`).
- Soporte retrocompatible en `UserModel.verifyPassword`: identifica hashes que inicien con `$2a$` o `$2b$` y hashes legados creados con PBKDF2 (`salt:hash`).

## 2. Tokens JWT y Renovación (HU12, HU13, HU14)
- **Access Tokens:** Firmados con HMAC-SHA256 (`signJWT`), expiración de 1 hora.
- **Refresh Tokens:** Firmados con HMAC-SHA256 (`signRefreshToken`), expiración de 7 días.
- **Almacenamiento de Estados (`RefreshTokenStore`):** Permite verificar si un token se encuentra activo o ha sido revocado (`status: 'revoked'`).
- **Middleware `requireAuth`:** Valida la estructura de 3 segmentos del JWT, la firma criptográfica y la fecha de expiración (`exp`), inyectando en `req.user` la identidad del usuario autenticado.

## 3. Rate Limiting Especializado (HU08, HU18)
- **Global:** 100 peticiones / minuto por IP (`rateLimiter`).
- **Login:** Máximo de 5 intentos en ventanas de 15 minutos (`createLoginRateLimiter`).
  - Indexación dual: por dirección IP (`ip:<ip>`) y por identificador (`user:<email/username>`).
  - Bloqueo extendido: duplica la ventana de espera ante persistencia de ataques de fuerza bruta.
  - Auditoría: almacena registros en `rateLimitAuditLogs` ante intentos fallidos (401) y bloqueos (429).

## 4. Sanitización y Prevención de Inyecciones (HU19)
- **Escape HTML:** Escapa `&`, `<`, `>`, `"`, `'` y anula pseudo-protocolos `javascript:` para mitigar XSS.
- **Detección SQLi:** Inspecciona patrones característicos como `UNION SELECT`, `; DROP TABLE`, `' OR 1=1 --`, etc.
- **Detección NoSQLi:** Detecta y bloquea objetos con claves que comiencen con `$`.
- **Detección de Polución de Prototipos:** Bloquea entradas que contengan `__proto__`, `constructor` o `prototype`.
- **Null Bytes:** Rechaza cadenas que incluyan caracteres nulos (`\0` o `%00`).