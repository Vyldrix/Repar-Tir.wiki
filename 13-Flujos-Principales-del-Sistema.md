# 13. Flujos Principales del Sistema

## Metadatos de la Documentación
- **Qué información contiene:** Diagramas de secuencia actualizados con la renovación de tokens y la sanitización perimetral.
- **Qué información ya tenemos:** Controladores, middlewares y modelos implementados.
- **Qué información falta:** Interacción con interfaces de usuario [POR DEFINIR].
- **Qué documentar más adelante:** Flujos de recuperación de contraseñas.

---

## 1. Flujo de Login y Emisión de Tokens (Bcrypt + JWT)

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Cliente HTTP
    participant Sanitizer as sanitizationMiddleware
    participant RateLimiter as loginRateLimiter
    participant AuthCtrl as AuthController
    participant UserMod as UserModel
    participant DB as SQLite

    Cliente->>Sanitizer: POST /api/auth/login
    Sanitizer->>RateLimiter: Entrada limpia
    RateLimiter->>AuthCtrl: Menor a 5 intentos
    AuthCtrl->>UserMod: findByEmail() o findByUsername()
    UserMod->>DB: prisma.user.findFirst()
    DB-->>UserMod: Datos de usuario (passwordHash)
    UserMod-->>AuthCtrl: Usuario encontrado
    AuthCtrl->>UserMod: verifyPassword(plain, hash)
    Note over UserMod: bcrypt.compare()
    
    alt Contraseña Válida
        AuthCtrl->>AuthCtrl: signJWT() + signRefreshToken()
        AuthCtrl-->>Cliente: 200 OK { token, accessToken, refreshToken }
    else Contraseña Inválida
        AuthCtrl-->>Cliente: 401 Unauthorized
        Note over RateLimiter: Registra auditoría (FAILED_LOGIN_ATTEMPT)
    end
```

## 2. Flujo de Renovación de Token (`/refresh`)

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Cliente HTTP
    participant AuthCtrl as AuthController
    participant TokenStore as RefreshTokenStore
    participant UserMod as UserModel

    Cliente->>AuthCtrl: POST /refresh { refreshToken }
    AuthCtrl->>AuthCtrl: verifyRefreshToken(token)
    AuthCtrl->>TokenStore: get(refreshToken)
    
    alt Token Revocado o Inexistente
        TokenStore-->>AuthCtrl: Revoked
        AuthCtrl-->>Cliente: 403 Forbidden { message: "Refresh token revocado" }
    else Token Activo y Válido
        AuthCtrl->>UserMod: findById(userId)
        UserMod-->>AuthCtrl: Usuario existe
        AuthCtrl->>AuthCtrl: signJWT({ userId, username, email })
        AuthCtrl-->>Cliente: 200 OK { accessToken, token }
    end
```

## 3. Flujo de Prevención IDOR en Listas

```mermaid
sequenceDiagram
    autonumber
    actor Atacante as Usuario B (Token Válido)
    participant AuthMiddleware as requireAuth
    participant ListCtrl as ListController
    participant DB as SQLite

    Atacante->>AuthMiddleware: PUT /api/lists/:id (Lista creada por Usuario A)
    AuthMiddleware->>ListCtrl: req.user.id = B
    ListCtrl->>DB: prisma.list.findUnique(id)
    DB-->>ListCtrl: Retorna lista (list.userId = A)
    
    Note over ListCtrl: list.userId !== req.user.id
    ListCtrl-->>Atacante: 403 Forbidden { message: "No tienes permiso para editar esta lista" }
```