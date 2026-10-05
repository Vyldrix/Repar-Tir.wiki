# 19. Roadmap del Proyecto

## Metadatos de la Documentación
- **Qué información contiene:** Estado consolidado de todas las historias de usuario y fases planificadas.
- **Qué información ya tenemos:** Totalidad de las ramas HU01 a HU20 fusionadas en el código base.
- **Qué información falta:** Cronograma de versiones mayores de frontend [POR DEFINIR].
- **Qué documentar más adelante:** Versiones productivas taggeadas (`v1.0.0`).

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
| **Fase 3: Expansión Productiva** | Interfaz gráfica de usuario (Frontend web/móvil) | 🔵 PLANIFICADO |
| | Modelo relacional para ítems de listas (`ListItem`) | 🔵 PLANIFICADO |
| | Migración del ORM a PostgreSQL | 🔵 PLANIFICADO |
| | Contenerización con Docker y Docker Compose | 🔵 PLANIFICADO |