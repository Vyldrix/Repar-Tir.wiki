# 14. Testing y Control de Calidad (QA)

## Metadatos de la Documentación
- **Qué información contiene:** Descripción de la suite de 78 pruebas automatizadas de integración con Vitest y Supertest, cobertura y validación de la colección Bruno.
- **Qué información ya tenemos:** Archivo `tests/app.test.ts` con más de 1.700 líneas y 78 pruebas pasando al 100%.
- **Qué información falta:** Pruebas de estrés y benchmarking con K6 [Fase futura].
- **Qué documentar más adelante:** Integración de reportes de cobertura en SonarQube o Codecov.

---

## 1. Estrategia de Testing
El proyecto combina pruebas de integración automáticas de caja negra/gris con **Vitest + Supertest** y pruebas estructuradas de endpoints mediante **Bruno**.

## 2. Cobertura de Pruebas en `tests/app.test.ts`
La suite incluye **78 pruebas automatizadas** agrupadas temáticamente:
- **Salud del Sistema:** Respuesta 200 de `GET /api/health`.
- **Registro y Bcrypt:** Creación exitosa, cifrado Bcrypt, rechazo de contraseñas cortas y control de duplicados (409).
- **Login y Rate Limit:** Validación por email/username, rechazo con 401, y bloqueo con 429 al exceder 5 intentos.
- **Listas y Anti-IDOR:** Aislamiento total de recursos y bloqueo con 403 Forbidden ante intentos de modificación/borrado cruzado entre usuarios.
- **Sanitización:** Rechazo de inyecciones SQL (`' OR 1=1 --`), NoSQL (`$gt`), caracteres nulos (`\0`) y polución de prototipos (`__proto__`).
- **Máquina de Estados (HU24 y HU25):** Transiciones válidas y rechazo explícito con 400 ante transiciones prohibidas (`ELIMINADA ➔ BORRADOR`, etc.).
- **Idempotencia (HU26):** Deduplicación ante múltiples envíos con la misma cabecera `Idempotency-Key`.
- **Cierre de Sesión (HU27):** Revocación de refresh tokens y rechazo posterior en `/refresh`.
- **Procesamiento Asíncrono y SSE (HU28):** Tarea pesada en Worker Thread y canal de streaming de eventos.
- **Contenerización Docker (HU29):** Comprobación de existencia y sintaxis de `Dockerfile` y `docker-compose.yml`.
- **Frontend Web (HU30 y HU36):** Existencia de archivos estáticos y respuesta 200 en `/app` con controles de cálculo y papelera.
- **Colección Docente Bruno (HU31):** Presencia y validación de los 8 escenarios de cátedra en `bruno/Evaluacion-Docente/`.
- **Gestión de Ítems y Cálculo de Gastos (HU32 y HU33):** Subtotales por ítem, sumatoria consolidada `totalAmount`, prorrateo exacto por persona `amountPerPerson`, validaciones numéricas y protección IDOR sobre ítems.
- **Papelera de Reciclaje y Purga de 30 Días (HU34 y HU35):** Soft delete al invocar `DELETE`, exclusión de búsquedas, listado con días restantes en `/trash`, restauración con `POST /api/lists/:id/restore`, protección IDOR y purga definitiva de registros de más de 30 días.
- **Colección Bruno de Ítems y Papelera (HU37):** Comprobación de archivos `.bru` en `bruno/Items-y-Gastos/` y `bruno/Papelera/`.

## 3. Comandos de Ejecución
```bash
# Ejecutar la suite completa de 78 pruebas
npm test

# Ejecutar con reporte de cobertura
npm run test:coverage

# Verificación de tipos estáticos
npm run typecheck

# Análisis de linter
npm run lint
```

## 4. Métricas de Ejecución
- **Total de pruebas:** 78 pasadas (0 fallidas).
- **Tiempo de ejecución promedio:** ~6 a 8 segundos.
- **Aislamiento:** Cada bloque de prueba limpia sus datos mediante `beforeAll` y `afterAll` en Prisma.
