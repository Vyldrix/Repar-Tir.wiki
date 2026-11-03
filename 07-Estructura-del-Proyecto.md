# 07. Estructura del Proyecto

## Metadatos de la Documentación
- **Qué información contiene:** Árbol de archivos y descripción de responsabilidades tras la integración de las 41 historias de usuario (HU01 a HU41).
- **Qué información ya tenemos:** Repositorio local sincronizado, compilado y testeado con 96 pruebas modulares.
- **Qué información falta:** Directorios para microservicios adicionales en contenedores independientes [Fase futura].
- **Qué documentar más adelante:** Estructura de despliegue en Kubernetes o Terraform.

---

## 1. Árbol de Archivos del Repositorio

```text
repar-tir/
├── .github/
│   └── workflows/
│       └── ci.yml                     # Pipeline automatizado de GitHub Actions (Node 20 y 22)
├── bruno/                             # Colección oficial de endpoints de Bruno (HU20, HU31, HU37, HU40, HU41)
│   ├── Autenticacion/                 # Requests de registro, login, refresh, logout y Google OAuth
│   ├── environments/                  # Entornos Local y Production
│   ├── Evaluacion-Docente/            # Escenarios de prueba de cátedra
│   ├── Health/                        # Request de health check
│   ├── Items-y-Gastos/                # Requests CRUD de ítems, cantidades fraccionarias y cálculo de gastos
│   ├── Listas/                        # Requests CRUD de listas, búsqueda, idempotencia y estados
│   ├── Papelera/                      # Requests de papelera, soft delete, restore, vaciado inmediato y purga
│   └── bruno.json                     # Metadatos del manifiesto de la colección
├── frontend/                          # Interfaz Web de usuario (HU30, HU36, HU40, HU41)
│   ├── app.js                         # Lógica interactiva cliente, Google Identity Services, SSE y toasts
│   ├── index.html                     # Estructura del panel de control, selector de unidades y papelera
│   └── styles.css                     # Estilos glassmorphism, estados activos de pestañas y modales oscuros
├── prisma/
│   ├── migrations/                    # Historial de migraciones SQL
│   └── schema.prisma                  # Esquema relacional Prisma (User con googleId, List, ListItem con Float y unit)
├── src/
│   ├── controllers/
│   │   ├── auth.controller.ts         # Registro, login, refresh, logout, revocación y Google OAuth
│   │   └── list.controller.ts         # Endpoints de listas, ítems, papelera, vaciado y SSE
│   ├── dtos/
│   │   ├── auth.dto.ts                # DTOs de autenticación y Google OAuth
│   │   ├── item.dto.ts                # DTOs de ítems con quantity decimal y unit
│   │   └── list.dto.ts                # DTOs de listas con cálculo de gastos y papelera
│   ├── grpc/
│   │   └── auth.grpc.ts               # Servidor y cliente gRPC para verificación OAuth2 con Google (HU41)
│   ├── lib/
│   │   └── prisma.ts                  # Singleton de PrismaClient
│   ├── middlewares/
│   │   ├── auth.middleware.ts         # requireAuth, requireRole, JWT, RefreshStore
│   │   ├── cors.middleware.ts         # Whitelist de dominios autorizados
│   │   ├── rate-limit.middleware.ts   # Rate limit global y rate limit de login
│   │   └── sanitization.middleware.ts # Prevención SQLi, NoSQLi, XSS, Prototype Pollution
│   ├── models/
│   │   ├── list-item.model.ts         # Modelo DAO para la tabla list_items (cantidades Float y unit)
│   │   ├── list.model.ts              # Modelo DAO para lists con soft delete, borrado permanente y búsqueda
│   │   └── user.model.ts              # Modelo DAO para usuarios, hash Bcrypt y cuentas Google
│   ├── proto/
│   │   └── auth.proto                 # Definición del contrato Protocol Buffers para gRPC AuthService (HU41)
│   ├── routes/
│   │   ├── auth.routes.ts             # Rutas /api/auth (Login, Registro, Google OAuth, Refresh, Logout)
│   │   └── list.routes.ts             # Rutas /api/lists (CRUD, ítems, papelera, vaciado, eventos SSE)
│   ├── services/
│   │   ├── list.service.ts            # Lógica nuclear: gastos proporcionales, papelera, idempotencia y estados
│   │   └── sse.service.ts             # Worker Thread asíncrono y streaming de eventos SSE
│   ├── app.ts                         # Configuración central de Express, API Gateway y servicio de /app
│   └── index.ts                       # Punto de arranque, microservicio gRPC (50051) y cron de purga
├── tests/                             # Suite modularizada de 96 pruebas automatizadas (HU39)
│   ├── auth.test.ts                   # Pruebas de registro, login, refresh, logout y tokens (10 tests)
│   ├── frontend-ui.test.ts            # Pruebas de servicio estático y headers de frontend (4 tests)
│   ├── grpc-auth.test.ts              # Pruebas de gRPC AuthService y Google OAuth (9 tests)
│   ├── health-and-security.test.ts    # Pruebas de /health, CORS, Rate Limit, Sanitización e IDOR (9 tests)
│   ├── items.test.ts                  # Pruebas de CRUD de ítems, unidades y decimales (7 tests)
│   ├── lists.test.ts                  # Pruebas de CRUD de listas, búsqueda, paginación e idempotencia (30 tests)
│   ├── trash.test.ts                  # Pruebas de papelera, soft delete, vaciado y restauración (5 tests)
│   └── unit.test.ts                   # Pruebas unitarias de modelos, DTOs y validaciones (22 tests)
├── .env.example                       # Plantilla de variables de entorno (incluye GOOGLE_CLIENT_ID y GRPC_PORT)
├── docker-compose.yml                 # Orquestación de contenedores y volúmenes persistentes
├── Dockerfile                         # Multi-stage build optimizado para producción
├── eslint.config.mjs                  # Configuración de ESLint con typescript-eslint
├── package.json                       # Metadatos, scripts y dependencias npm
├── stryker.config.json                # Configuración de Mutation Testing
├── tsconfig.json                      # Configuración del compilador TypeScript
└── vitest.config.ts                   # Configuración del framework Vitest (fileParallelism: false)
```
