# 11. Autenticación, Autorización y Seguridad

## Metadatos de la Documentación
- **Qué información contiene:** Especificación técnica de Bcrypt, OAuth 2.0 con Google federado vía gRPC, JWT, Refresh Tokens, Rate Limiting, Sanitización y mitigación IDOR.
- **Qué información ya tenemos:** Código en `src/middlewares/`, `src/grpc/auth.grpc.ts`, `src/proto/auth.proto` y `src/models/user.model.ts`.
- **Qué información falta:** Persistencia externa para revocación de tokens y rate limiting (Redis) [Fase de escalabilidad].
- **Qué documentar más adelante:** Certificados SSL y balanceadores de carga en la nube.

---

## 1. Cifrado con Bcrypt (HU11)
- Factor de costo: 10 salt rounds (`BCRYPT_SALT_ROUNDS`).
- Soporte retrocompatible en `UserModel.verifyPassword`: identifica hashes que inicien con `$2a$` o `$2b$` y hashes legados creados con PBKDF2 (`salt:hash`).
- Para cuentas autenticadas exclusivamente mediante Google OAuth 2.0, el campo `passwordHash` se inicializa con cadena vacía (`""`), bloqueando intentos de inicio de sesión tradicional con contraseñas en blanco.

## 2. Autenticación Federada con Google OAuth 2.0 vía gRPC (HU41)
- **Microservicio Desacoplado:** La lógica de autenticación federada corre en un microservicio gRPC independiente (`src/grpc/auth.grpc.ts`) escuchando en el puerto `50051`.
- **Contrato Protocol Buffers (`src/proto/auth.proto`):**
  ```protobuf
  syntax = "proto3";
  package auth;

  service AuthService {
    rpc VerifyGoogleToken (VerifyGoogleTokenRequest) returns (VerifyGoogleTokenResponse);
  }

  message VerifyGoogleTokenRequest {
    string idToken = 1;
  }

  message VerifyGoogleTokenResponse {
    bool success = 1;
    string userId = 2;
    string email = 3;
    string username = 4;
    string message = 5;
  }
  ```
- **Verificación Criptográfica:** El microservicio utiliza la librería oficial `google-auth-library` (`OAuth2Client.verifyIdToken`) para validar la firma digital, el emisor (`accounts.google.com`) y el `audience` contra la variable de entorno `GOOGLE_CLIENT_ID`.
- **Vinculación Transparente de Cuentas (Auto-link):**
  - Si el usuario existe por `googleId`, se autentica directamente.
  - Si el usuario existe por `email` (creado previamente con contraseña tradicional), el microservicio asocia su `googleId` preservando la contraseña anterior, unificando la cuenta.
  - Si el usuario no existe, se registra automáticamente utilizando su nombre de perfil Google como `username` base.
- **Emisión Estándar:** El controlador emite los tokens JWT estándar del sistema, asegurando total interoperabilidad con las rutas protegidas.

## 3. Tokens JWT y Renovación (HU12, HU13, HU14)
- **Access Tokens:** Firmados con HMAC-SHA256 (`signJWT`), expiración de 1 hora.
- **Refresh Tokens:** Firmados con HMAC-SHA256 (`signRefreshToken`), expiración de 7 días.
- **Almacenamiento de Estados (`RefreshTokenStore`):** Permite verificar si un token se encuentra activo o ha sido revocado (`status: 'revoked'`).
- **Middleware `requireAuth`:** Valida la estructura de 3 segmentos del JWT, la firma criptográfica y la fecha de expiración (`exp`), inyectando en `req.user` la identidad del usuario autenticado.

## 4. Rate Limiting Especializado (HU08, HU18)
- **Global:** 100 peticiones / minuto por IP (`rateLimiter`).
- **Login:** Máximo de 5 intentos en ventanas de 15 minutos (`createLoginRateLimiter`).
  - Indexación dual: por dirección IP (`ip:<ip>`) y por identificador (`user:<email/username>`).
  - Bloqueo extendido: duplica la ventana de espera ante persistencia de ataques de fuerza bruta.
  - Auditoría: almacena registros en `rateLimitAuditLogs` ante intentos fallidos (401) y bloqueos (429).

## 5. Sanitización y Prevención de Inyecciones (HU19)
- **Escape HTML:** Escapa `&`, `<`, `>`, `"`, `'` y anula pseudo-protocolos `javascript:` para mitigar XSS.
- **Detección SQLi:** Inspecciona patrones característicos como `UNION SELECT`, `; DROP TABLE`, `' OR 1=1 --`, etc.
- **Detección NoSQLi:** Detecta y bloquea objetos con claves que comiencen con `$`.
- **Detección de Polución de Prototipos:** Bloquea entradas que contengan `__proto__`, `constructor` o `prototype`.
- **Null Bytes:** Rechaza cadenas que incluyan caracteres nulos (`\0` o `%00`).

## 6. Cabeceras de Seguridad y Content Security Policy
- El servidor inyecta cabeceras de blindaje HTTP: `Strict-Transport-Security` (`max-age=31536000`), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` (o configurado para permitir `accounts.google.com`), y directivas CSP para la carga de bibliotecas de Google Identity Services (`https://accounts.google.com/gsi/client`).
