# 16. Git y Metodología de Trabajo

## Metadatos de la Documentación
- **Qué información contiene:** Flujo de trabajo, convenciones de ramas y trazabilidad de las 41 Historias de Usuario (HU01 - HU41).
- **Qué información ya tenemos:** Historial completo de commits, merges y suites de prueba en el repositorio.
- **Qué información falta:** Reglas de branch protection en GitHub Enterprise [Fase futura].
- **Qué documentar más adelante:** Lanzamiento de versiones semánticas etiquetadas con git tags (`v1.0.0`).

---

## 1. Metodología de Ramas
El proyecto utiliza GitFlow adaptado por Historias de Usuario (HU):
- `main`: Rama de producción estable.
- `develop`: Rama de integración continua.
- `developerLautaro` / `developerMayra`: Ramas de trabajo activas de los desarrolladores.
- `HU#<Número>-<descripción>` / `feat/hu<Número>-<descripción>`: Ramas de características desarrolladas mediante TDD y fusionadas mediante Pull Requests sin conflictos.

---

## 2. Matriz de Historias de Usuario (HU01 - HU41)

| Historia | Descripción | Estado |
| :--- | :--- | :---: |
| **HU01** | Lógica de formulario y registro de usuarios | 🟢 IMPLEMENTADO |
| **HU02** | Lógica de inicio de sesión | 🟢 IMPLEMENTADO |
| **HU03** | Creación de listas | 🟢 IMPLEMENTADO |
| **HU04** | Edición de listas | 🟢 IMPLEMENTADO |
| **HU05** | Eliminación de listas | 🟢 IMPLEMENTADO |
| **HU06** | Consulta y búsqueda de listas con paginación | 🟢 IMPLEMENTADO |
| **HU07** | Seguridad, cifrado y JWT | 🟢 IMPLEMENTADO |
| **HU08** | Tiempos de respuesta y Rate Limiting global | 🟢 IMPLEMENTADO |
| **HU09** | Integración Continua con GitHub Actions | 🟢 IMPLEMENTADO |
| **HU10** | Persistencia relacional con Prisma ORM y SQLite | 🟢 IMPLEMENTADO |
| **HU11** | Cifrado de contraseñas mediante hash con Bcrypt | 🟢 IMPLEMENTADO |
| **HU12** | Validación reforzada de credenciales con JWT en login | 🟢 IMPLEMENTADO |
| **HU13** | Renovación de tokens mediante `/refresh` y Refresh Tokens | 🟢 IMPLEMENTADO |
| **HU14** | Middleware `requireAuth` estricto | 🟢 IMPLEMENTADO |
| **HU15** | Middleware factoría `requireRole` para control de roles | 🟢 IMPLEMENTADO |
| **HU16** | Protección contra vulnerabilidades IDOR | 🟢 IMPLEMENTADO |
| **HU17** | Configuración de orígenes autorizados en CORS | 🟢 IMPLEMENTADO |
| **HU18** | Rate limiting específico y auditoría en login | 🟢 IMPLEMENTADO |
| **HU19** | Sanitización contra inyecciones SQL, NoSQL y XSS | 🟢 IMPLEMENTADO |
| **HU20** | Colección oficial de endpoints en Bruno | 🟢 IMPLEMENTADO |
| **HU21** | Modificación del pipeline para despliegue en Render | 🟢 IMPLEMENTADO |
| **HU22** | Implementación de capa de servicios `ListService` | 🟢 IMPLEMENTADO |
| **HU23** | Modelado de estados de lista en Prisma (`BORRADOR`, `CONFIRMADA`, `ELIMINADA`) | 🟢 IMPLEMENTADO |
| **HU24** | Endpoint `PATCH /api/lists/:id/status` y máquina de estados | 🟢 IMPLEMENTADO |
| **HU25** | Tests de integración para transiciones de estado válidas e inválidas | 🟢 IMPLEMENTADO |
| **HU26** | Idempotencia en creación de listas mediante `Idempotency-Key` | 🟢 IMPLEMENTADO |
| **HU27** | Endpoint `POST /api/auth/logout` y revocación comprobable de tokens | 🟢 IMPLEMENTADO |
| **HU28** | Procesamiento asíncrono en Worker Thread y canal SSE | 🟢 IMPLEMENTADO |
| **HU29** | Dockerfile multi-stage y Docker Compose | 🟢 IMPLEMENTADO |
| **HU30** | Interfaz web de usuario en `frontend/` servida en `/app` | 🟢 IMPLEMENTADO |
| **HU31** | Colección Bruno con escenarios de evaluación docente | 🟢 IMPLEMENTADO |
| **HU32** | Modelado de `ListItem`, `participantsCount` y `deletedAt` en Prisma y DTOs | 🟢 IMPLEMENTADO |
| **HU33** | Endpoints de ítems y cálculo automático de gastos repartidos | 🟢 IMPLEMENTADO |
| **HU34** | Papelera de reciclaje (soft delete) y restauración con protección IDOR | 🟢 IMPLEMENTADO |
| **HU35** | Purga automática y periódica de listas tras 30 días en papelera | 🟢 IMPLEMENTADO |
| **HU36** | Frontend interactivo con carga de ítems, reparto en vivo y panel de papelera | 🟢 IMPLEMENTADO |
| **HU37** | Colección Bruno para ítems, reparto de gastos y ciclo de papelera | 🟢 IMPLEMENTADO |
| **HU38** | Suite completa de pruebas de integración para ítems y papelera | 🟢 IMPLEMENTADO |
| **HU39** | Modularización de la suite de pruebas en 8 suites temáticas con 96 tests en Vitest | 🟢 IMPLEMENTADO |
| **HU40** | Unidades de medida (`u.`, `kg`, `g`, `L`, `ml`, etc.), cantidades fraccionarias continuas, reparto condicionado a confirmación, vaciado manual inmediato y pulido UI/UX con toasts | 🟢 IMPLEMENTADO |
| **HU41** | Autenticación federada con Google OAuth 2.0 desacoplada vía microservicio gRPC (puerto 50051), Google Identity Services y auto-vinculación de cuentas | 🟢 IMPLEMENTADO |

---

## 3. Equipo de Desarrollo
- **Lautaro Loyola** ([@Vyldrix](https://github.com/Vyldrix))
- **Mayra Moyano** ([@MayraMoy](https://github.com/MayraMoy))
