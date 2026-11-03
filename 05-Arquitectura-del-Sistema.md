# 05. Arquitectura del Sistema

## Metadatos de la Documentación
- **Qué información contiene:** Diagrama arquitectónico en capas actualizado con microservicio gRPC de autenticación, capa de servicios, worker threads, Server-Sent Events (SSE), interfaz web y persistencia relacional.
- **Qué información ya tenemos:** Código desacoplado en `src/grpc/`, `src/proto/`, `src/services/`, `src/controllers/`, `src/models/` y `frontend/`.
- **Qué información falta:** Arquitectura de microservicios distribuida multi-nodo [Fase futura].
- **Qué documentar más adelante:** Despliegue con balanceador de carga Nginx o Envoy.

---

## 1. Diagrama de Arquitectura Multicapa y Microservicio gRPC

```mermaid
flowchart TD
    Client["Cliente (Navegador /app / Google GSI / Bruno / Vitest)"] --> App["src/app.ts (Express 5 API Gateway)"]

    subgraph StaticFrontend ["Capa Web Estática (/app)"]
        HTML["frontend/index.html"]
        CSS["frontend/styles.css (Glassmorphism & Toasts)"]
        JS["frontend/app.js (Cliente SSE, Fetch & Google GIS)"]
    end
    App -.-> StaticFrontend

    subgraph Perimetral ["Capa Perimetral & Seguridad"]
        CORS["cors.middleware.ts (Whitelist)"]
        Sanitize["sanitization.middleware.ts (SQLi, NoSQLi, XSS)"]
        HSTS["Security Headers (HSTS, Anti-sniff, X-Frame)"]
        GlobalRate["rate-limit.middleware.ts (Global: 100 req/min)"]
    end

    App --> CORS --> Sanitize --> HSTS --> GlobalRate

    subgraph Routing ["Capa de Rutas"]
        HealthRoute["/api/health"]
        AuthRoute["/api/auth (Login, Register & Google OAuth)"]
        RefreshRoute["/refresh, /logout, /revoke"]
        ListRoute["/api/lists (CRUD, Ítems, Papelera, SSE)"]
    end

    GlobalRate --> Routing

    subgraph AuthLayer ["Seguridad y Autorización"]
        RequireAuth["requireAuth (Valida firma y payload JWT)"]
        RequireRole["requireRole (Valida roles de usuario)"]
    end

    ListRoute --> RequireAuth --> RequireRole

    subgraph Controllers ["Capa de Controladores"]
        AuthController["AuthController"]
        ListController["ListController"]
    end

    AuthRoute --> AuthController
    RefreshRoute --> AuthController
    RequireRole --> ListController

    subgraph MicroserviceGRPC ["Microservicio gRPC de Autenticación (Puerto 50051)"]
        GRPCServer["src/grpc/auth.grpc.ts (AuthService)"]
        ProtoContract["src/proto/auth.proto"]
        GoogleVerifier["google-auth-library (OAuth2Client)"]
        GRPCServer -.-> ProtoContract
        GRPCServer --> GoogleVerifier
    end

    AuthController -.->|"gRPC Client (RPC VerifyGoogleToken)"| GRPCServer

    subgraph Services ["Capa de Lógica de Negocio (Servicios)"]
        ListService["ListService (Idempotencia, Cálculos, Unidades, Papelera, Máquina de Estados)"]
        SseService["SseService (Worker Thread & Event Stream)"]
    end

    ListController --> ListService
    ListController --> SseService

    subgraph Models ["Capa de Modelos y Dominio"]
        UserModel["UserModel (Bcrypt, Salt Rounds 10, Google Accounts)"]
        ListModel["ListModel (Listas, Soft Delete y Búsqueda)"]
        ListItemModel["ListItemModel (Ítems, Cantidades Float y Unidades)"]
        TokenStore["RefreshTokenStore (Tokens Activos/Revocados)"]
    end

    AuthController --> UserModel
    AuthController --> TokenStore
    GRPCServer --> UserModel
    ListService --> ListModel
    ListService --> ListItemModel

    subgraph Database ["Persistencia Relacional"]
        PrismaClient["Prisma Client Singleton"]
        SQLite[("SQLite Database (dev.db)")]
    end

    UserModel --> PrismaClient
    ListModel --> PrismaClient
    ListItemModel --> PrismaClient
    PrismaClient --> SQLite
```

## 2. Responsabilidades por Capa y Componente

### 🌐 Interfaz Web Frontend (`frontend/`)
- Servida directamente en la ruta `/app` mediante middleware estático de Express.
- Componentes modulares de interfaz: pestañas activas mutuamente excluyentes (login/register y activas/papelera), selector dinámico de unidades de medida (`u.`, `kg`, `g`, `L`, `ml`, `pack`, `doc.`), modales emergentes oscuros, toasts flotantes de confirmación y botón de inicio con Google Identity Services (`#googleGsiButtonContainer`).

### 🛡️ Seguridad Perimetral
- **CORS Whitelist:** Admite orígenes autorizados o peticiones del mismo origen.
- **Sanitización profunda:** Inspecciona recursivamente parámetros de ruta, query y cuerpo para neutralizar SQLi, NoSQLi (`$gt`, `$ne`), caracteres nulos (`\0`), XSS y prototype pollution (`__proto__`).
- **Rate Limiting Multicapa:** Límite global por IP (100 req/min) y límite estricto de fuerza bruta sobre el login tradicional (5 intentos/15 min).

### ⚡ Microservicio gRPC de Autenticación (`src/grpc/auth.grpc.ts`)
- Desacoplamiento de la federación de identidades mediante RPC sobre HTTP/2 utilizando `@grpc/grpc-js` y `@grpc/proto-loader`.
- Contrato formal definido en `src/proto/auth.proto` con el servicio `AuthService` y el método `VerifyGoogleToken`.
- Verifica criptográficamente el token ID recibido desde el cliente utilizando `OAuth2Client` de `google-auth-library` contra el Client ID configurado en variables de entorno.
- Delega en `UserModel.findOrCreateByGoogle` para resolver la creación automática o vinculación transparente por correo electrónico.

### 💼 Capa de Servicios (`ListService`, `SseService`)
- **`ListService`:**
  - Idempotencia estricta mediante cabecera `Idempotency-Key`.
  - Soporte de cantidades decimales fraccionarias (`Float`) y unidades de medida.
  - Fórmulas de cálculo proporcional para gramos y mililitros ($precio \times cantidad / 1000$).
  - Reparto condicionado al estado `CONFIRMADA`.
  - Gestión integral de papelera: envío directo a papelera, vaciado inmediato (`days=0`), borrado permanente selectivo y restauración con bloqueo tras purga.
  - Máquina de estados finita (`BORRADOR ➔ CONFIRMADA ➔ ELIMINADA`).
- **`SseService`:** Ejecuta tareas pesadas de balanceo en Worker Threads asíncronos (`worker_threads`) y emite el progreso en tiempo real a través de Server-Sent Events.

### 🗄️ Capa de Modelos y Persistencia
- Patrón DAO desacoplado (`UserModel`, `ListModel`, `ListItemModel`, `RefreshTokenStore`).
- Instancia única de `PrismaClient` conectada a SQLite (`prisma/dev.db`), garantizando integridad referencial con borrado en cascada e índices secundarios (`userId`, `listId`, `googleId`).
