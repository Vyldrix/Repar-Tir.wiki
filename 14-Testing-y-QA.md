# 14. Testing y Control de Calidad (QA)

## Metadatos de la Documentación
- **Qué información contiene:** Descripción de la suite modularizada de **85 pruebas automatizadas** con Vitest y Supertest, Mutation Testing con Stryker y validación de la colección Bruno.
- **Qué información ya tenemos:** 7 suites modulares en `tests/` con 85 pruebas pasando al 100% (HU38, HU39 y HU40).
- **Qué información falta:** Pruebas de estrés y benchmarking con K6 [Fase futura].
- **Qué documentar más adelante:** Integración de reportes de cobertura en SonarQube o Codecov.

---

## 1. Estrategia de Testing y Arquitectura Modular (HU39)
El proyecto aplica **Test-Driven Development (TDD)** combinando pruebas unitarias, pruebas de integración HTTP con **Vitest + Supertest**, **Mutation Testing con Stryker** (`stryker.config.json`) y pruebas estructuradas de contratos mediante **Bruno**.

Para garantizar la mantenibilidad y el principio de responsabilidad única, la suite se encuentra dividida en **7 módulos independientes** bajo `tests/` junto con un módulo de utilidades compartidas (`tests/helpers/test-setup.ts`):

| Archivo de Prueba | Dominio / Responsabilidad | Pruebas |
| :--- | :--- | :---: |
| `tests/health-and-security.test.ts` | Healthcheck (`GET /api/health`), JWT, cabeceras HSTS (HU07), latencia `< 200 ms` y Rate Limiting (HU08). | 9 |
| `tests/auth.test.ts` | Registro con Bcrypt, validación de formatos, login por email/username, renovación `/refresh` y revocación en `/logout` (HU27). | 10 |
| `tests/lists.test.ts` | CRUD de listas, búsqueda paginada, máquina de estados (`BORRADOR ➔ CONFIRMADA ➔ ELIMINADA`), idempotencia (`Idempotency-Key`), anti-IDOR y Worker Thread + SSE (HU28). | 30 |
| `tests/items.test.ts` | Participantes (`participantsCount`), alta/edición/baja de ítems, cálculo de `totalAmount` y `amountPerPerson`, y protección anti-IDOR (HU32 y HU33). | 6 |
| `tests/trash.test.ts` | Papelera de reciclaje (*soft delete*), consulta con días restantes, restauración, anti-IDOR y purga física de expiradas (+30 días) (HU34 y HU35). | 4 |
| `tests/unit.test.ts` | Pruebas unitarias directas de `ListService` y `SseService`, arquitectura modular (HU39), Docker (HU29), Render (HU21) y colecciones Bruno (HU20, HU31, HU37). | 22 |
| `tests/frontend-ui.test.ts` | Verificación de modales oscuros sin `alert`/`prompt`/`confirm`, sistema de notificaciones Toast, buscador en vivo, gestión SSE y activos en `/app` (HU40). | 4 |

---

## 2. Ejecución Determinística sobre SQLite
En `vitest.config.ts` se establece `fileParallelism: false` para que las suites modulares operen secuencialmente sobre la base de datos SQLite sin condiciones de carrera entre archivos, limpiando las tablas mediante `registerStandardTestHooks()` en `tests/helpers/test-setup.ts`.

## 3. Comandos de Ejecución
```bash
# Ejecutar las 7 suites modulares (85 pruebas)
npm test

# Ejecutar con reporte de cobertura V8
npm run test:coverage

# Verificación de tipos estáticos
npm run typecheck

# Análisis de linter (0 errores)
npm run lint
```

## 4. Métricas de Ejecución
- **Total de suites:** 7 pasadas (0 fallidas).
- **Total de pruebas:** 85 pasadas (0 fallidas).
- **Aislamiento:** Limpieza transaccional en `beforeAll` / `afterAll` y reseteo de ventanas de Rate Limiting en `beforeEach`.
