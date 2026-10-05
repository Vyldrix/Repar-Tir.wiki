# 05. Arquitectura del Sistema

## Metadatos de la Documentación
- **Qué información contiene:** Diagrama arquitectónico actualizado con todos los middlewares perimetrales, capas del backend y flujo de datos.
- **Qué información ya tenemos:** Código completo en `src/`.
- **Qué información falta:** Topología de red en nube con balanceadores de carga [POR DEFINIR].
- **Qué documentar más adelante:** Contenerización con Docker y Docker Compose.

---

## 1. Diagrama de Arquitectura Multicapa

```mermaid
flowchart TD
    Client["Cliente HTTP (Frontend / Bruno / Supertest)"] --> App["src/app.ts (Express 5)"]

    subgraph Perimetral ["Capa Perimetral & Seguridad"]
        CORS["cors.middleware.ts (Whitelist)"]
        Sanitize["sanitization.middleware.ts (SQLi, NoSQLi, XSS)"]
        HSTS["Security Headers (HSTS, Anti-sniff, X-Frame)"]
        GlobalRate["rate-limit.middleware.ts (Global: 100 req/min)"]
    end

    App --> CORS --> Sanitize --> HSTS --> GlobalRate

    subgraph Routing ["Capa de Rutas"]
        HealthRoute["/api/health"]
        AuthRoute["/api/auth (Login con Rate Limiter dedicado)"]
        RefreshRoute["/refresh y /api/refresh"]
        ListRoute["/api/lists (Protegido con requireAuth)"]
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

    subgraph Models ["Capa de Modelos y Dominio"]
        UserModel["UserModel (Bcrypt, Salt Rounds 10)"]
        ListModel["ListModel (Paginación e Índices)"]
        TokenStore["RefreshTokenStore (Tokens Activos/Revocados)"]
    end

    AuthController --> UserModel
    AuthController --> TokenStore
    ListController --> ListModel

    subgraph Database ["Persistencia Relacional"]
        PrismaClient["Prisma Client Singleton"]
        SQLite[("SQLite Database (dev.db)")]
    end

    UserModel --> PrismaClient
    ListModel --> PrismaClient
    PrismaClient --> SQLite
```

## 2. Responsabilidades por Capa
- **Seguridad Perimetral:** Valida orígenes cruzados (CORS), limpia y desinfecta payloads contra inyecciones y aplica limitación de tasa antes de que la petición toque los controladores.
- **Rutas y Middlewares de Autenticación:** Verifican credenciales JWT válidas y roles requeridos para la ejecución.
- **Controladores:** Procesan la solicitud HTTP, transforman DTOs y gestionan códigos de estado acordes a la especificación REST.
- **Modelos y Persistencia:** Ejecutan las operaciones en base de datos mediante el cliente tipado de Prisma.