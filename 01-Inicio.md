# 01. Inicio

## Metadatos de la Documentación
- **Qué información contiene:** Presentación general de Repar-Tir, propósito del software, estado de avance global y mapa de navegación de la Wiki.
- **Qué información ya tenemos:** Sistema 100% implementado con 40 Historias de Usuario (HU01 a HU40), base de datos con ítems relacionales, papelera con retención de 30 días, frontend web pulido con modales oscuros y toasts, suite de tests modularizada y colección Bruno.
- **Qué información falta:** Migración a base de datos de producción cliente/servidor (PostgreSQL) para alta concurrencia masiva [Fase futura].
- **Qué documentar más adelante:** Integración con pasarelas de pago y notificaciones push.

---

## 1. Visión General
**Repar-Tir** es una plataforma integral desarrollada con Node.js, Express 5 y TypeScript concebida bajo principios de arquitectura en capas, diseño tipado y seguridad en profundidad. Su propósito central es **organizar eventos grupales y calcular el reparto equitativo de gastos** entre múltiples personas, administrando los ítems asociados, mitigando vulnerabilidades críticas (OWASP) y garantizando la persistencia segura con papelera de reciclaje y restauración.

## 2. Estado de Madurez del Proyecto
- 🟢 **Completado e Integrado (HU01 a HU40):** 
  - **Fase 1 (HU01 a HU10):** Servidor HTTP, autenticación básica, CRUD de listas, paginación, rate limit global, persistencia relacional Prisma y CI en GitHub Actions.
  - **Fase 2 (HU11 a HU20):** Cifrado Bcrypt, renovación de tokens (`/refresh`), middleware `requireAuth`, autorización `requireRole`, protección IDOR, CORS estricto, rate limit especializado en login, sanitización perimetral y colección Bruno inicial.
  - **Fase 3 (HU21 a HU31):** Despliegue en Render, capa de servicios `ListService`, estados de lista (`BORRADOR`, `CONFIRMADA`, `ELIMINADA`), idempotencia con `Idempotency-Key`, logout con revocación, Worker Threads asíncronos con SSE, Dockerfile multi-stage, interfaz web frontend en `frontend/` y colección Bruno para evaluación docente.
  - **Fase 4 (HU32 a HU38):** Modelo de ítems (`ListItem`) con precios y cantidades, conteo de personas (`participantsCount`), cálculo automático de gastos totales y por persona, papelera de reciclaje (soft delete), retención y purga automática a los 30 días, restauración inmediata, ampliación del frontend interactivo, colecciones de Bruno (`Items-y-Gastos/` y `Papelera/`) y pruebas de integración.
  - **Fase 5 (HU39 y HU40):** Modularización y separación de responsabilidades de la suite de pruebas en 7 archivos por dominio (`85 tests`) y pulido integral de UI/UX del frontend (modales oscuros Glassmorphism, sistema de notificaciones Toast, buscador en vivo y gestión limpia de conexiones SSE).

## 3. Índice de Navegación de la Wiki
1. [01. Inicio / Introducción](Home.md)
2. [02. Descripción General y Alcance](02-Descripcion-General-y-Alcance.md)
3. [03. Requerimientos del Sistema (RF y RNF)](03-Requerimientos-del-Sistema.md)
4. [04. Reglas de Negocio](04-Reglas-de-Negocio.md)
5. [05. Arquitectura del Sistema](05-Arquitectura-del-Sistema.md)
6. [06. Tecnologías y Dependencias](06-Tecnologias-y-Dependencias.md)
7. [07. Estructura del Proyecto](07-Estructura-del-Proyecto.md)
8. [08. Base de Datos y Modelo de Datos](08-Base-de-Datos-y-Modelos.md)
9. [09. Backend y Catálogo de API](09-Backend-y-Catalogo-API.md)
10. [10. Frontend](10-Frontend.md)
11. [11. Autenticación, Autorización y Seguridad](11-Autenticacion-Autorizacion-y-Seguridad.md)
12. [12. Roles y Permisos (RBAC)](12-Roles-y-Permisos.md)
13. [13. Flujos Principales del Sistema](13-Flujos-Principales-del-Sistema.md)
14. [14. Testing y Control de Calidad (QA)](14-Testing-y-QA.md)
15. [15. Deployment e Infraestructura](15-Deployment-e-Infraestructura.md)
16. [16. Git y Metodología de Trabajo](16-Git-y-Metodologia-de-Trabajo.md)
17. [17. Decisiones Técnicas (ADR)](17-Decisiones-Tecnicas-ADR.md)
18. [18. Problemas Conocidos y Limitaciones](18-Problemas-Conocidos-y-Limitaciones.md)
19. [19. Roadmap del Proyecto](19-Roadmap.md)
20. [20. Manual de Usuario y Colección Bruno](20-Manual-de-Usuario-y-Coleccion-Bruno.md)
