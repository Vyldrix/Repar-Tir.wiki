# 13. Flujos Principales del Sistema

## Metadatos de la Documentación
- **Qué información contiene:** Diagramas de secuencia Mermaid actualizados con autenticación clásica, Google OAuth 2.0 vía gRPC, mitigación IDOR, cálculo proporcional con unidades y ciclo de papelera con vaciado inmediato.
- **Qué información ya tenemos:** Controladores, microservicio gRPC, servicios, modelos y endpoints en funcionamiento.
- **Qué información falta:** Flujos de recuperación de contraseñas por correo [Fase futura].
- **Qué documentar más adelante:** Flujos de conciliación bancaria si se integra pagos.

---

## 1. Flujo de Autenticación Federada con Google OAuth 2.0 y gRPC (HU41)

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Navegador Web (/app)
    participant GoogleGIS as Google Identity Services
    participant Express as Express API Gateway
    participant AuthCtrl as AuthController
    participant GrpcClient as gRPC Client (auth.grpc.ts)
    participant GrpcServer as gRPC AuthService (:50051)
    participant GoogleSDK as Google OAuth2Client
    participant UserMod as UserModel
    participant DB as SQLite

    Cliente->>GoogleGIS: Usuario inicia sesión con Google
    GoogleGIS-->>Cliente: idToken (JWT firmado por Google)
    Cliente->>Express: POST /api/auth/google { idToken }
    Express->>AuthCtrl: googleLogin(req, res)
    AuthCtrl->>GrpcClient: verifyGoogleToken(idToken)
    GrpcClient->>GrpcServer: RPC VerifyGoogleToken (Protocol Buffers HTTP/2)
    GrpcServer->>GoogleSDK: verifyIdToken({ idToken, audience })
    GoogleSDK-->>GrpcServer: Payload verificado (email, name, sub)
    GrpcServer->>UserMod: findOrCreateByGoogle(email, name, googleId)
    UserMod->>DB: prisma.user.upsert / findUnique
    DB-->>UserMod: Usuario sincronizado en base de datos
    UserMod-->>GrpcServer: Objeto de usuario
    GrpcServer-->>GrpcClient: Response { success: true, userId, email, username }
    GrpcClient-->>AuthCtrl: Datos de usuario autenticado
    AuthCtrl->>AuthCtrl: signJWT() + signRefreshToken()
    AuthCtrl-->>Cliente: 200 OK { token, accessToken, refreshToken, user }
```

---

## 2. Flujo de Login Tradicional (Bcrypt + JWT)

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Cliente HTTP (/app o Bruno)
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
        AuthCtrl-->>Cliente: 200 OK { token, accessToken, refreshToken, user }
    else Contraseña Inválida
        AuthCtrl-->>Cliente: 401 Unauthorized
        Note over RateLimiter: Registra auditoría (FAILED_LOGIN_ATTEMPT)
    end
```

---

## 3. Flujo de Carga de Ítems, Unidades Variables y Reparto Condicionado (HU33, HU40)

```mermaid
sequenceDiagram
    autonumber
    actor Usuario as Usuario Autenticado
    participant ListCtrl as ListController
    participant ListSvc as ListService
    participant ItemMod as ListItemModel
    participant ListMod as ListModel
    participant DB as SQLite

    Usuario->>ListCtrl: POST /api/lists/:id/items { name, price, quantity: 250, unit: "g" }
    ListCtrl->>ListSvc: addItem(listId, userId, itemData)
    ListSvc->>ListMod: findById(listId)
    ListMod-->>ListSvc: Lista encontrada (verifica titularidad)

    alt Usuario no es propietario
        ListSvc-->>Usuario: 403 Forbidden
    else Es propietario y datos válidos
        ListSvc->>ItemMod: create(listId, itemData)
        ItemMod->>DB: prisma.listItem.create()
        DB-->>ItemMod: Ítem persistido con cantidad decimal y unidad
        ListSvc->>ListMod: findById(listId) con include: items
        ListMod-->>ListSvc: Lista con todos sus ítems
        Note over ListSvc: Subtotal ("g"): price * (250 / 1000)<br/>totalAmount = sum(subtotales)<br/>Si BORRADOR: amountPerPerson = "Pendiente"<br/>Si CONFIRMADA: amountPerPerson = totalAmount / participantsCount
        ListSvc-->>Usuario: 201 Created { list, totalAmount, amountPerPerson }
    end
```

---

## 4. Flujo de Papelera, Vaciado Inmediato y Restauración (HU34, HU35, HU40)

```mermaid
sequenceDiagram
    autonumber
    actor Usuario as Usuario Autenticado
    participant ListSvc as ListService
    participant ListMod as ListModel
    participant Cron as Purga (30d o Manual)
    participant DB as SQLite

    rect rgb(250, 240, 230)
    Note over Usuario,DB: 1. Soft Delete a Papelera (Acción Unificada)
    Usuario->>ListSvc: DELETE /api/lists/:id
    ListSvc->>ListMod: moveToTrash(id) -> set deletedAt = now(), status = "ELIMINADA"
    ListMod->>DB: prisma.list.update()
    ListSvc-->>Usuario: 200 OK (Enviada a papelera)
    end

    rect rgb(235, 245, 255)
    Note over Usuario,DB: 2. Restauración de Papelera
    Usuario->>ListSvc: POST /api/lists/:id/restore
    ListSvc->>ListMod: restore(id) -> set deletedAt = null, status = "BORRADOR"
    ListMod->>DB: prisma.list.update()
    ListSvc-->>Usuario: 200 OK (Lista activa nuevamente)
    end

    rect rgb(255, 235, 235)
    Note over Usuario,DB: 3. Vaciado Inmediato o Purga Expirada (+30 Días)
    Usuario->>ListSvc: DELETE /api/lists/trash/purge?days=0
    ListSvc->>ListMod: purgeExpiredTrash(cutoff = now)
    ListMod->>DB: prisma.list.deleteMany(deletedAt <= cutoff)
    Note over DB: Destrucción física definitiva de listas e ítems en cascada
    ListSvc-->>Usuario: 200 OK { purgedCount: N }
    end
```

---

## 5. Flujo de Prevención IDOR en Listas

```mermaid
sequenceDiagram
    autonumber
    actor Atacante as Usuario B (Token Válido)
    participant AuthMiddleware as requireAuth
    participant ListCtrl as ListController
    participant ListSvc as ListService
    participant ListMod as ListModel

    Atacante->>AuthMiddleware: PUT /api/lists/:id (Lista creada por Usuario A)
    AuthMiddleware->>ListCtrl: req.user.id = B
    ListCtrl->>ListSvc: update(id, userId: B, data)
    ListSvc->>ListMod: findById(id)
    ListMod-->>ListSvc: Retorna lista (list.userId = A)
    
    Note over ListSvc: list.userId !== req.user.id
    ListSvc-->>Atacante: 403 Forbidden { message: "No tienes permiso para editar esta lista" }
```
