# 07. Estructura del Proyecto

## Metadatos de la Documentación
- **Qué información contiene:** Árbol de archivos y descripción de responsabilidades tras la integración de las 40 historias de usuario.
- **Qué información ya tenemos:** Repositorio local sincronizado y compilado con suites de pruebas modularizadas.
- **Qué información falta:** Directorios para microservicios adicionales [Fase futura].
- **Qué documentar más adelante:** Estructura de despliegue en Kubernetes si aplica.

---

## 1. Árbol de Archivos del Repositorio

```text
repar-tir/
├── .github/
│   └── workflows/
│       └── ci.yml                     # Pipeline automatizado de GitHub Actions (Node 20 y 22)
├── bruno/                             # Colección oficial de endpoints de Bruno (HU20, HU31, HU37)
│   ├── Autenticacion/                 # Requests de registro, login y logout
│   ├── environments/                  # Entornos Local y Production
│   ├── Evaluacion-Docente/            # 8 escenarios de prueba exigidos por la cátedra (HU31)
│   ├── Health/                        # Request de health check
│   ├── Items-y-Gastos/                # Requests CRUD de ítems y cálculo de gastos (HU37)
│   ├── Listas/                        # Requests CRUD de listas, búsqueda y estados
│   ├── Papelera/                      # Requests de papelera, soft delete, restore y purga (HU37)
│   └── bruno.json                     # Metadatos del manifiesto de la colección
├── frontend/                          # Interfaz Web de usuario (HU30, HU36 y HU40)
│   ├── app.js                         # Lógica interactiva cliente, modales, toasts, SSE y API
│   ├── index.html                     # Estructura del panel de control, modales y papelera
│   └── styles.css                     # Estilos dark mode, glassmorphism y animaciones
├── prisma/
│   ├── migrations/                    # Historial de migraciones SQL (init, status, idempotency, items)
│   └── schema.prisma                  # Esquema relacional Prisma (User, List, ListItem)
├── src/
│   ├── controllers/
│   │   ├── auth.controller.ts         # Registro, login, refresh, logout y revocación
│   │   └── list.controller.ts         # Endpoints de listas, ítems, papelera y SSE
│   ├── dtos/
│   │   ├── auth.dto.ts                # DTOs de autenticación
│   │   ├── item.dto.ts                # DTOs de ítems individuales (HU32)
│   │   └── list.dto.ts                # DTOs de listas con cálculo de gastos y papelera
│   ├── lib/
│   │   └── prisma.ts                  # Singleton de PrismaClient
│   ├── middlewares/
│   │   ├── auth.middleware.ts         # requireAuth, requireRole, JWT, RefreshStore
│   │   ├── cors.middleware.ts         # Whitelist de dominios autorizados
│   │   ├── rate-limit.middleware.ts   # Rate limit global y rate limit de login
│   │   └── sanitization.middleware.ts # Prevención SQLi, NoSQLi, XSS, Prototype Pollution
│   ├── models/
│   │   ├── list-item.model.ts         # Modelo DAO para la tabla list_items (HU33)
│   │   ├── list.model.ts              # Modelo DAO para lists con soft delete y búsqueda
│   │   └── user.model.ts              # Modelo DAO para usuarios y hash Bcrypt
│   ├── routes/
│   │   ├── auth.routes.ts             # Rutas /api/auth
│   │   └── list.routes.ts             # Rutas /api/lists (CRUD, ítems, papelera, SSE)
│   ├── services/
│   │   ├── list.service.ts            # Lógica nuclear: gastos, papelera, idempotencia y estados
│   │   └── sse.service.ts             # Worker Thread asíncrono y streaming de eventos SSE
│   ├── app.ts                         # Configuración central de Express y servicio de /app
│   └── index.ts                       # Punto de arranque y tarea programada de purga de papelera
├── tests/                             # Suite modularizada de 85 pruebas automatizadas (HU38, HU39, HU40)
│   ├── helpers/
│   │   └── test-setup.ts              # Limpieza de base de datos, hooks y helpers de sesión
│   ├── auth.test.ts                   # Pruebas de registro, login, refresh y logout
│   ├── frontend-ui.test.ts            # Pruebas de UI/UX, modales, toasts y activos en /app (HU40)
│   ├── health-and-security.test.ts    # Salud, JWT, HSTS y Rate Limiting
│   ├── items.test.ts                  # Pruebas de ítems, participantes y reparto financiero
│   ├── lists.test.ts                  # Pruebas de listas, estados, idempotencia, IDOR y SSE
│   ├── trash.test.ts                  # Pruebas de papelera (soft delete), restore y purga
│   └── unit.test.ts                   # Pruebas unitarias de servicios e infraestructura (HU39)
├── .env.example                       # Plantilla de variables de entorno
├── docker-compose.yml                 # Orquestación de contenedores y volúmenes persistentes (HU29)
├── Dockerfile                         # Multi-stage build optimizado para producción (HU29)
├── eslint.config.mjs                  # Configuración de ESLint con typescript-eslint
├── package.json                       # Metadatos, scripts y dependencias npm
├── stryker.config.json                # Configuración de Mutation Testing
├── tsconfig.json                      # Configuración del compilador TypeScript
└── vitest.config.ts                   # Configuración del framework Vitest (fileParallelism: false)
```
