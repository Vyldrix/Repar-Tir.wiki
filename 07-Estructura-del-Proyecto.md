# 07. Estructura del Proyecto

## Metadatos de la Documentación
- **Qué información contiene:** Árbol de archivos y descripción de responsabilidades tras fusionar las 20 historias de usuario.
- **Qué información ya tenemos:** Repositorio local sincronizado.
- **Qué información falta:** Directorio de vistas o assets estáticos [POR DEFINIR: innecesario en API pura].
- **Qué documentar más adelante:** Directorios de scripts de despliegue o contenedores.

---

## 1. Árbol de Archivos del Repositorio

```text
repar-tir/
├── .github/
│   └── workflows/
│       └── ci.yml                     # Pipeline automatizado de GitHub Actions
├── bruno/                             # Colección de API para Bruno (HU20)
│   ├── Autenticacion/
│   │   ├── Iniciar Sesion.bru         # Request de login
│   │   └── Registrar Usuario.bru      # Request de registro
│   ├── environments/
│   │   ├── Local.bru                  # Variables de entorno local
│   │   └── Production.bru             # Variables de entorno producción
│   ├── Health/
│   │   └── Verificar Estado.bru       # Request de health check
│   ├── Listas/
│   │   ├── Actualizar Lista.bru       # Request PUT /api/lists/:id
│   │   ├── Buscar Listas.bru          # Request POST /api/lists/search
│   │   ├── Crear Lista.bru            # Request POST /api/lists
│   │   └── Eliminar Lista.bru         # Request DELETE /api/lists/:id
│   └── bruno.json                     # Metadatos de la colección
├── prisma/
│   ├── migrations/                    # Historial de migraciones SQL
│   └── schema.prisma                  # Esquema Prisma (User, List)
├── src/
│   ├── controllers/
│   │   ├── auth.controller.ts         # Registro, login, refresh y revoke
│   │   └── list.controller.ts         # CRUD y búsqueda de listas
│   ├── dtos/
│   │   ├── auth.dto.ts                # DTOs de autenticación
│   │   └── list.dto.ts                # DTOs de listas
│   ├── lib/
│   │   └── prisma.ts                  # Singleton de PrismaClient
│   ├── middlewares/
│   │   ├── auth.middleware.ts         # requireAuth, requireRole, JWT, RefreshStore
│   │   ├── cors.middleware.ts         # Whitelist de dominios autorizados
│   │   ├── rate-limit.middleware.ts   # Rate limit global y rate limit de login
│   │   └── sanitization.middleware.ts # Prevención SQLi, NoSQLi, XSS, Prototype Pollution
│   ├── models/
│   │   ├── list.model.ts              # Modelo de listas
│   │   └── user.model.ts              # Modelo de usuarios y Bcrypt
│   ├── routes/
│   │   ├── auth.routes.ts             # Rutas /api/auth
│   │   └── list.routes.ts             # Rutas /api/lists
│   ├── app.ts                         # Configuración central de Express
│   └── index.ts                       # Punto de arranque del servidor
├── tests/
│   └── app.test.ts                    # Suite completa de pruebas de integración
├── .env.example                       # Plantilla de variables de entorno
├── eslint.config.mjs                  # Configuración de ESLint
├── package.json                       # Configuración npm
├── tsconfig.json                      # Configuración TypeScript
└── vitest.config.ts                   # Configuración Vitest
```