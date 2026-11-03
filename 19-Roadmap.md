# 19. Roadmap del Proyecto

## Metadatos de la Documentación
- **Qué información contiene:** Estado consolidado de todas las historias de usuario (HU01 a HU41) y fases planificadas.
- **Qué información ya tenemos:** Totalidad de las 41 Historias de Usuario fusionadas e integradas en el código base con 96 pruebas superadas.
- **Qué información falta:** Cronograma de versiones móviles nativas [Fase futura].
- **Qué documentar más adelante:** Versiones productivas etiquetadas (`v1.0.0`).

---

## 1. Estado Consolidado del Roadmap

| Fase | Funcionalidad / Módulo | Estado |
| :--- | :--- | :---: |
| **Fase 1: Base de la API** | Servidor Express 5, TypeScript y health check | 🟢 IMPLEMENTADO |
| | Registro de usuarios y control de duplicados (HU01) | 🟢 IMPLEMENTADO |
| | Inicio de sesión básico (HU02) | 🟢 IMPLEMENTADO |
| | CRUD de listas y búsqueda paginada (HU03 a HU06) | 🟢 IMPLEMENTADO |
| | Seguridad básica y JWT (HU07) | 🟢 IMPLEMENTADO |
| | Rate limiting global (HU08) | 🟢 IMPLEMENTADO |
| | Pipeline de CI con GitHub Actions (HU09) | 🟢 IMPLEMENTADO |
| | Persistencia relacional con Prisma ORM (HU10) | 🟢 IMPLEMENTADO |
| **Fase 2: Blindaje de Seguridad** | Hash seguro con Bcrypt (10 rounds) (HU11) | 🟢 IMPLEMENTADO |
| | Validación JWT estricta y modular (HU12) | 🟢 IMPLEMENTADO |
| | Renovación de tokens mediante `/refresh` (HU13) | 🟢 IMPLEMENTADO |
| | Middleware `requireAuth` modular (HU14) | 🟢 IMPLEMENTADO |
| | Middleware factoría `requireRole` (HU15) | 🟢 IMPLEMENTADO |
| | Protección contra ataques IDOR (HU16) | 🟢 IMPLEMENTADO |
| | Whitelist y políticas estrictas de CORS (HU17) | 🟢 IMPLEMENTADO |
| | Rate limiting dedicado y auditoría en login (HU18) | 🟢 IMPLEMENTADO |
| | Sanitización perimetral (SQLi, NoSQLi, XSS) (HU19) | 🟢 IMPLEMENTADO |
| | Colección de endpoints en Bruno (HU20) | 🟢 IMPLEMENTADO |
| **Fase 3: Arquitectura y Despliegue** | Modificación del pipeline para despliegue en Render (HU21) | 🟢 IMPLEMENTADO |
| | Capa de servicios `ListService` y desacoplamiento (HU22) | 🟢 IMPLEMENTADO |
| | Máquina de estados de lista (`BORRADOR`, `CONFIRMADA`, `ELIMINADA`) (HU23, HU24, HU25) | 🟢 IMPLEMENTADO |
| | Idempotencia en creación con `Idempotency-Key` (HU26) | 🟢 IMPLEMENTADO |
| | Cierre de sesión y revocación de tokens comprobable (HU27) | 🟢 IMPLEMENTADO |
| | Procesamiento asíncrono en Worker Thread y canal SSE (HU28) | 🟢 IMPLEMENTADO |
| | Contenerización con Docker y Docker Compose (HU29) | 🟢 IMPLEMENTADO |
| | Interfaz Web de pruebas en `frontend/` servida en `/app` (HU30) | 🟢 IMPLEMENTADO |
| | Colección Bruno para evaluación docente (HU31) | 🟢 IMPLEMENTADO |
| **Fase 4: Gastos y Papelera** | Modelado relacional de ítems (`ListItem`), personas y papelera en Prisma (HU32) | 🟢 IMPLEMENTADO |
| | Endpoints CRUD de ítems y cálculo automático de gastos por participante (HU33) | 🟢 IMPLEMENTADO |
| | Papelera de reciclaje (soft delete) y restauración con protección IDOR (HU34) | 🟢 IMPLEMENTADO |
| | Purga automática periódica tras 30 días de retención en papelera (HU35) | 🟢 IMPLEMENTADO |
| | Actualización del frontend con cuadro de cálculo en vivo y panel de papelera (HU36) | 🟢 IMPLEMENTADO |
| | Colección Bruno para ítems, cálculo de gastos y ciclo de papelera (HU37) | 🟢 IMPLEMENTADO |
| | Suite completa de pruebas de integración para ítems y papelera (HU38) | 🟢 IMPLEMENTADO |
| **Fase 5: Testing Modular, UX y gRPC** | Modularización completa de la suite de pruebas en 8 suites con 96 tests (HU39) | 🟢 IMPLEMENTADO |
| | Cantidades decimales continuas (`Float`) y unidades de medida (`kg`, `g`, `L`, etc.) (HU40) | 🟢 IMPLEMENTADO |
| | Reparto de gasto condicionado a confirmación de lista (HU40) | 🟢 IMPLEMENTADO |
| | Vaciado manual inmediato de papelera (`days=0`) y borrado permanente (HU40) | 🟢 IMPLEMENTADO |
| | Pulido de Frontend con toasts reactivos y pestañas mutuamente excluyentes (HU40) | 🟢 IMPLEMENTADO |
| | Microservicio gRPC de autenticación en puerto 50051 y contrato protobuf (HU41) | 🟢 IMPLEMENTADO |
| | Google OAuth 2.0 en frontend, GIS button y auto-vinculación de cuentas (HU41) | 🟢 IMPLEMENTADO |
| **Fase 6: Escalabilidad Futura** | Migración del motor de base de datos a PostgreSQL en la nube | 🔵 PLANIFICADO |
| | Almacén de sesiones y rate limiting distribuido con Redis | 🔵 PLANIFICADO |
| | Aplicación móvil nativa multiplataforma (React Native / Flutter) | 🔵 PLANIFICADO |
| | Integración con pasarelas de pago y billeteras digitales | 🔵 PLANIFICADO |
