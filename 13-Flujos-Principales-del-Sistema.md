# 13. Flujos Principales del Sistema

## Metadatos de la Documentación
- **Qué información contiene:** Diagramas de secuencia Mermaid actualizados con los flujos de autenticación, IDOR, cálculo de gastos y ciclo de papelera con retención de 30 días.
- **Qué información ya tenemos:** Controladores, servicios, modelos y endpoints en funcionamiento.
- **Qué información falta:** Flujos de recuperación de contraseñas por correo [Fase futura].
- **Qué documentar más adelante:** Flujos de conciliación bancaria si se integra pagos.

---

## 1. Flujo de Login y Emisión de Tokens (Bcrypt + JWT)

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
        AuthCtrl-->>Cliente: 200 OK { token, accessToken, refreshToken }
    else Contraseña Inválida
        AuthCtrl-->>Cliente: 401 Unauthorized
        Note over RateLimiter: Registra auditoría (FAILED_LOGIN_ATTEMPT)
    end
```

---

## 2. Flujo de Carga de Ítems y Cálculo de Gastos (HU33)

```mermaid
sequenceDiagram
    autonumber
    actor Usuario as Usuario Autenticado
    participant ListCtrl as ListController
    participant ListSvc as ListService
    participant ItemMod as ListItemModel
    participant ListMod as ListModel
    participant DB as SQLite

    Usuario->>ListCtrl: POST /api/lists/:id/items { name, price, quantity }
    ListCtrl->>ListSvc: addItem(listId, userId, itemData)
    ListSvc->>ListMod: findById(listId)
    ListMod-->>ListSvc: Lista encontrada (verifica titularidad)

    alt Usuario no es propietario
        ListSvc-->>Usuario: 403 Forbidden
    else Es propietario y datos válidos
        ListSvc->>ItemMod: create(listId, itemData)
        ItemMod->>DB: prisma.listItem.create()
        DB-->>ItemMod: Ítem persistido
        ListSvc->>ListMod: findById(listId) con include: items
        ListMod-->>ListSvc: Lista con todos sus ítems
        Note over ListSvc: totalAmount = sum(price * qty)<br/>amountPerPerson = totalAmount / participantsCount
        ListSvc-->>Usuario: 201 Created { list, totalAmount, amountPerPerson }
    end
```

---

## 3. Flujo de Papelera de Reciclaje, Restauración y Purga (HU34 y HU35)

```mermaid
sequenceDiagram
    autonumber
    actor Usuario as Usuario Autenticado
    participant ListSvc as ListService
    participant ListMod as ListModel
    participant Cron as Tarea Purga (30d)
    participant DB as SQLite

    rect rgb(250, 240, 230)
    Note over Usuario,DB: 1. Soft Delete a Papelera
    Usuario->>ListSvc: DELETE /api/lists/:id
    ListSvc->>ListMod: moveToTrash(id) -> set deletedAt = now()
    ListMod->>DB: prisma.list.update()
    ListSvc-->>Usuario: 200 OK (Enviada a papelera)
    end

    rect rgb(235, 245, 255)
    Note over Usuario,DB: 2. Restauración de Papelera
    Usuario->>ListSvc: POST /api/lists/:id/restore
    ListSvc->>ListMod: restore(id) -> set deletedAt = null
    ListMod->>DB: prisma.list.update()
    ListSvc-->>Usuario: 200 OK (Lista activa nuevamente)
    end

    rect rgb(255, 235, 235)
    Note over Cron,DB: 3. Purga Automática (+30 Días)
    Cron->>ListSvc: purgeExpiredTrash(30)
    ListSvc->>ListMod: purgeExpiredTrash(cutoff = now - 30d)
    ListMod->>DB: prisma.list.deleteMany(deletedAt <= cutoff)
    Note over DB: Borrado en cascada de ítems en SQLite
    DB-->>Cron: Registros eliminados definitivamente
    end
```

---

## 4. Flujo de Prevención IDOR en Listas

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
