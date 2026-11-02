# 05. Arquitectura del Sistema

## Metadatos de la Documentación
- **Qué información contiene:** Diagrama arquitectónico en capas actualizado con capa de servicios, concurrencia, paralelismo con worker threads, Server-Sent Events (SSE), interfaz web y flujo de datos.
- **Qué información ya tenemos:** Código desacoplado en `src/services/`, `src/controllers/`, `src/models/` y `frontend/`.
- **Qué información falta:** Arquitectura de microservicios o réplicas distribuidas [Fase futura].
- **Qué documentar más adelante:** Despliegue con balanceador de carga Nginx o Envoy.

---

## 1. Diagrama de Arquitectura Multicapa

```mermaid
flowchart TD
    Client["Cliente (Navegador /app / Bruno / Vitest)"] --> App["src/app.ts (Express 5)"]

    subgraph StaticFrontend ["Capa Web Estática (/app)"]
        HTML["frontend/index.html"]
        CSS["frontend/styles.css"]
        JS["frontend/app.js (Modales, Toasts, SSE & Fetch)"]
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
        AuthRoute["/api/auth (Login con Rate Limiter dedicado)"]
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

    subgraph Services ["Capa de Lógica de Negocio (Servicios)"]
        ListService["ListService (Idempotencia, Cálculos, Papelera, Máquina de Estados)"]
        SseService["SseService (Worker Thread & Event Stream)"]
    end

    ListController --> ListService
    ListController --> SseService

    subgraph Models ["Capa de Modelos y Dominio"]
        UserModel["UserModel (Bcrypt, Salt Rounds 10)"]
        ListModel["ListModel (Listas, Soft Delete y Búsqueda)"]
        ListItemModel["ListItemModel (Ítems, Cantidades y Precios)"]
        TokenStore["RefreshTokenStore (Tokens Activos/Revocados)"]
    end

    AuthController --> UserModel
    AuthController --> TokenStore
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

## 2. Responsabilidades por Capa
- **Interfaz Web Frontend (`frontend/`):** Provee la interfaz gráfica servida en `/app` con tema oscuro (*Tailwind CSS + Glassmorphism*), modales personalizados de edición, notificaciones *Toast*, buscador reactivo, carga de ítems con cálculo en vivo y papelera de reciclaje.
- **Seguridad Perimetral:** Valida orígenes cruzados (CORS), sanea y neutraliza vectores de inyección (SQL, NoSQL, XSS, prototype pollution) y aplica rate limiting multicapa antes de que el tráfico alcance la lógica interna.
- **Rutas y Autorización:** Mapea verbos HTTP y valida credenciales JWT mediante `requireAuth` y roles con `requireRole`.
- **Controladores (`ListController`, `AuthController`):** Desacoplados de la persistencia directa; reciben peticiones HTTP, extraen parámetros y delegan la ejecución en la capa de servicios.
- **Capa de Servicios (`ListService`, `SseService`):** Contiene la lógica nuclear:
  - Deduplicación e idempotencia mediante `Idempotency-Key`.
  - Cálculos matemáticos de subtotales, totales y costo por participante.
  - Gestión de papelera de reciclaje (soft delete), validación de retención de 30 días, restauración y purga física.
  - Máquina de estados finita (`BORRADOR ➔ CONFIRMADA ➔ ELIMINADA`).
  - Ejecución de tareas pesadas en segundo plano con Worker Threads y canal Server-Sent Events.
- **Modelos y Persistencia:** Modelos DAO (`ListModel`, `ListItemModel`, `UserModel`) que encapsulan consultas sobre Prisma ORM hacia SQLite con borrado en cascada e índices secundarios.

---

## 3. Persistencia, Concurrencia y Paralelismo

### A. Persistencia Relacional ACID
- **Prisma ORM + SQLite:** La instancia única `PrismaClient` (`src/lib/prisma.ts`) garantiza que la creación de una lista junto con sus ítems iniciales (`items: { create: [...] }`) se ejecute en una **transacción ACID atómica** (*Nested Writes*).
- **Integridad y Retención:** Relaciones protegidas con `onDelete: Cascade` y borrado lógico mediante el campo indexado `deletedAt` (`@@index([deletedAt])`).

### B. Concurrencia (Event Loop Asíncrono y Sincronización)
- **I/O No Bloqueante:** Toda la API opera con `async/await` y ejecuta consultas paginadas de conteo y listado concurrentemente mediante `Promise.all([prisma.list.count(...), prisma.list.findMany(...)])`.
- **Cerrojo en Vuelo para Idempotencia (`inFlightCreations`):** En `ListService.create`, un mapa `Map<string, Promise<List>>` sincroniza peticiones concurrentes que arriban en el mismo milisegundo con la misma `Idempotency-Key`, evitando condiciones de carrera (*race conditions*) antes del `INSERT` y respaldado por el índice único `@@unique([userId, idempotencyKey])`.
- **Streaming Concurrente (SSE):** `SseService` mantiene múltiples clientes HTTP conectados en simultáneo (`Map<string, Set<Response>>`) mediante `text/event-stream`.

### C. Paralelismo Real en CPU (`Worker Threads` + `libuv`)
- **Multithreading con `node:worker_threads`:** Al pasar una lista a `CONFIRMADA`, `SseService.triggerBackgroundConfirmation` instancia un hilo secundario (`new Worker(...)`) que ejecuta en paralelo el cómputo criptográfico (`crypto.pbkdf2Sync`) en otro núcleo de CPU sin bloquear el Event Loop principal.
- **Thread Pool Nativo (`bcrypt`):** El cifrado de contraseñas con 10 *salt rounds* se ejecuta en paralelo en los hilos C++ de `libuv`.
