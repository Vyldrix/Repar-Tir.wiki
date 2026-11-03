# 01. Inicio

## Metadatos de la Documentación
- **Qué información contiene:** Presentación general de Repar-Tir, propósito del software, estado de avance global y mapa de navegación de la Wiki.
- **Qué información ya tenemos:** Sistema 100% implementado con 41 Historias de Usuario (HU01 a HU41), microservicio gRPC de autenticación con Google OAuth 2.0, base de datos relacional con cantidades fraccionarias y unidades de medida, cálculo condicionado de reparto equitativo, papelera con retención de 30 días y vaciado manual inmediato, frontend web interactivo con toasts y 96 pruebas automatizadas.
- **Qué información falta:** Migración a base de datos cliente/servidor (PostgreSQL) para despliegues distribuidos multi-región [Fase futura].
- **Qué documentar más adelante:** Integración con pasarelas de pago y notificaciones push web.

---

## 1. Visión General
**Repar-Tir** es una plataforma integral desarrollada con Node.js, Express 5 y TypeScript concebida bajo principios de arquitectura en capas, diseño fuertemente tipado y seguridad en profundidad. Su propósito central es **organizar eventos grupales y calcular el reparto equitativo de gastos** entre múltiples personas, administrando ítems con cantidades decimales y unidades de medida (`kg`, `g`, `L`, `ml`, etc.), mitigando vulnerabilidades críticas (OWASP) y garantizando la persistencia segura con papelera de reciclaje y restauración. Además, ofrece inicio de sesión híbrido (Bcrypt/JWT local y Google OAuth 2.0 desacoplado vía gRPC en el puerto 50051).

## 2. Estado de Madurez del Proyecto
- 🟢 **Completado e Integrado (HU01 a HU41):** 
  - **Fase 1 (HU01 a HU10):** Servidor HTTP, autenticación básica, CRUD de listas, paginación, rate limit global, persistencia relacional Prisma y CI en GitHub Actions.
  - **Fase 2 (HU11 a HU20):** Cifrado Bcrypt, renovación de tokens (`/refresh`), middleware `requireAuth`, autorización `requireRole`, protección IDOR, CORS estricto, rate limit especializado en login, sanitización perimetral y colección Bruno inicial.
  - **Fase 3 (HU21 a HU31):** Despliegue en Render, capa de servicios `ListService`, estados de lista (`BORRADOR`, `CONFIRMADA`, `ELIMINADA`), idempotencia con `Idempotency-Key`, logout con revocación, Worker Threads asíncronos con SSE, Dockerfile multi-stage, interfaz web frontend en `frontend/` y colección Bruno para evaluación docente.
  - **Fase 4 (HU32 a HU38):** Modelo de ítems (`ListItem`) con precios y cantidades, conteo de personas (`participantsCount`), cálculo automático de gastos totales, papelera de reciclaje (soft delete) con retención de 30 días, restauración inmediata y suite de integración base.
  - **Fase 5 (HU39 a HU41):** 
    - **HU39 (Testing Modular):** Modularización completa de la suite de pruebas en 8 suites temáticas con 96 tests automáticos en Vitest.
    - **HU40 (Pulido UI/UX, Unidades Variables y Limpieza Manual):** Soporte de unidades de medida (`u.`, `kg`, `g`, `L`, `ml`, `pack`, `doc.`) con cantidades continuas fraccionarias (`Float`), cálculo proporcional de subtotales para gramos y mililitros, cálculo de reparto condicionado a la confirmación de la lista, unificación del flujo de eliminación, vaciado manual inmediato de la papelera (`days=0`), borrado permanente individual y rediseño de pestañas activas con notificaciones toast.
    - **HU41 (OAuth 2.0 con Google vía gRPC):** Microservicio gRPC de autenticación (`AuthService`, puerto 50051), integración de Google Identity Services en el frontend con vinculación transparente de cuentas por correo electrónico.

## 3. Índice de Navegación de la Wiki
1. [01. Inicio / Introducción](01-Inicio.md)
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
20. [19. Roadmap del Proyecto](19-Roadmap.md)
21. [20. Manual de Usuario y Colección Bruno](20-Manual-de-Usuario-y-Coleccion-Bruno.md)
