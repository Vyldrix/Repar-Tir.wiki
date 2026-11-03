# 14. Testing y Control de Calidad (QA)

## Metadatos de la Documentación
- **Qué información contiene:** Descripción de la suite modularizada de 96 pruebas automatizadas de integración y unitarias con Vitest y Supertest, cobertura y validación de la colección Bruno.
- **Qué información ya tenemos:** Carpeta `tests/` con 8 suites temáticas y 96 pruebas pasando al 100%.
- **Qué información falta:** Pruebas de estrés y benchmarking con K6 [Fase futura].
- **Qué documentar más adelante:** Integración de reportes de cobertura en SonarQube o Codecov.

---

## 1. Estrategia de Testing y Arquitectura Modular (HU39)
El proyecto implementa una estrategia de aseguramiento de calidad basada en pruebas unitarias y de integración desacopladas en **8 suites modulares** ejecutadas con **Vitest + Supertest**, complementadas con colecciones de prueba en **Bruno** y verificación de contratos RPC.

## 2. Inventario de Suites Modulares (`tests/`)

La suite completa totaliza **96 pruebas automatizadas** organizadas de forma limpia y mantenible:

| Suite de Test | Archivo | Cantidad | Alcance y Cobertura |
| :--- | :--- | :---: | :--- |
| **Salud y Seguridad** | `tests/health-and-security.test.ts` | 9 | `GET /api/health`, cabeceras de seguridad HSTS, CORS con whitelist, Rate Limiting global y por usuario, sanitización contra inyecciones SQLi, NoSQLi, XSS y Null Bytes. |
| **Autenticación Tradicional** | `tests/auth.test.ts` | 10 | Registro con Bcrypt (10 salt rounds), duplicados (409), login con email/username, Access Tokens (1h), Refresh Tokens (7d), endpoint `/refresh`, logout y revocación. |
| **Gestión de Listas** | `tests/lists.test.ts` | 30 | CRUD de listas, búsqueda textual, paginación (`page`, `limit`), aislamiento IDOR (403), idempotencia con `Idempotency-Key`, máquina de estados (`BORRADOR` ➔ `CONFIRMADA`), streaming SSE y worker threads. |
| **Ítems y Unidades** | `tests/items.test.ts` | 7 | Alta, edición y eliminación de ítems, cantidades fraccionarias (`quantity: Float`), unidades (`u.`, `kg`, `g`, `L`, `ml`, `pack`, `doc.`), prorrateo proporcional para gramos/mililitros y mitigación IDOR. |
| **Papelera y Purga** | `tests/trash.test.ts` | 5 | Envío a papelera (soft delete con `deletedAt`), listado con cuenta regresiva de 30 días, vaciado manual inmediato (`days=0`), borrado permanente individual y restauración activa. |
| **gRPC & Google OAuth** | `tests/grpc-auth.test.ts` | 9 | Servidor gRPC `AuthService` (puerto 50051), contrato `src/proto/auth.proto`, endpoint `POST /api/auth/google`, validación de tokens de Google, auto-link por email y `GET /api/auth/google/config`. |
| **Pruebas Unitarias** | `tests/unit.test.ts` | 22 | Métodos de modelos (`UserModel`, `ListModel`, `ListItemModel`), validaciones matemáticas de fórmulas de prorrateo, estados de token y DTOs de dominio. |
| **Frontend UI** | `tests/frontend-ui.test.ts` | 4 | Disponibilidad estática de `/app`, existencia de `index.html`, `styles.css` y `app.js`, headers CSP compatibles y contenedor de Google Identity Services. |

**Total de Pruebas:** **96 tests pasando al 100% (0 fallidos)**.

## 3. Comandos de Ejecución

```bash
# Ejecutar la suite modular completa de 96 pruebas
npm test

# Ejecutar con reporte de cobertura V8
npm run test:coverage

# Ejecutar en modo interactivo continuo
npm run test:watch

# Verificación de tipos estáticos con TypeScript
npm run typecheck

# Análisis estático de linter
npm run lint
```

## 4. Métricas de Ejecución
- **Total de pruebas:** 96 pasadas en 8 suites de test.
- **Tiempo de ejecución promedio:** ~4 a 6 segundos.
- **Aislamiento y Limpieza:** Cada suite limpia sus registros creados mediante `beforeAll` y `afterAll` utilizando transacciones directas en Prisma Client.
- **Integración Continua:** Validado en dos versiones LTS de Node.js (20.x y 22.x) mediante GitHub Actions.
