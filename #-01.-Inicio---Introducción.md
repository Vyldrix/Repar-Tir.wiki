# 01. Inicio / Introducción

## Metadatos de la Documentación
- **Qué información contiene:** Presentación general de Repar-Tir, propósito del software, estado de avance global y mapa de navegación de la Wiki.
- **Qué información ya tenemos:** Backend completamente implementado en Express 5, TypeScript, persistencia en Prisma/SQLite, colección Bruno y suites de seguridad y testing exhaustivas.
- **Qué información falta:** Aplicación cliente (frontend) y plataforma cloud de hosting [POR DEFINIR].
- **Qué documentar más adelante:** Integración con clientes web/móvil y manual de consumo para terceros.

---

## 1. Visión General
**Repar-Tir** es una plataforma backend concebida bajo principios de arquitectura en capas, diseño tipado y seguridad en profundidad. Su núcleo provee control de identidad, rotación de sesiones mediante JWT y refresh tokens, y administración de listas personales protegidas contra accesos no autorizados.

## 2. Estado de Madurez del Proyecto
- 🟢 **Completado e Integrado:** 
  - Historias de Usuario HU01 a HU10 (servidor HTTP, autenticación, CRUD de listas, paginación, rate limit global, persistencia relacional y CI).
  - Historias de Usuario HU11 a HU20 (hash con Bcrypt, renovación de tokens, middleware `requireAuth`, autorización `requireRole`, protección IDOR, CORS estricto, rate limit especializado en login, sanitización multicapa y colección Bruno).
- 🔵 **Planificado:**
  - Interfaz de usuario (frontend web/móvil) [POR DEFINIR].
  - Modelo relacional para ítems internos de listas (`ListItem`) [POR DEFINIR].
  - Migración del motor de base de datos a PostgreSQL para entornos cloud de alta concurrencia [POR DEFINIR].

## 3. Índice de Navegación de la Wiki
1. [01. Inicio / Introducción](Home)
2. [02. Descripción General y Alcance](02-Descripcion-General-y-Alcance)
3. [03. Requerimientos del Sistema (RF y RNF)](03-Requerimientos-del-Sistema)
4. [04. Reglas de Negocio](04-Reglas-de-Negocio)
5. [05. Arquitectura del Sistema](05-Arquitectura-del-Sistema)
6. [06. Tecnologías y Dependencias](06-Tecnologias-y-Dependencias)
7. [07. Estructura del Proyecto](07-Estructura-del-Proyecto)
8. [08. Base de Datos y Modelo de Datos](08-Base-de-Datos-y-Modelos)
9. [09. Backend y Catálogo de API](09-Backend-y-Catalogo-API)
10. [10. Frontend](10-Frontend)
11. [11. Autenticación, Autorización y Seguridad](11-Autenticacion-Autorizacion-y-Seguridad)
12. [12. Roles y Permisos (RBAC)](12-Roles-y-Permisos)
13. [13. Flujos Principales del Sistema](13-Flujos-Principales-del-Sistema)
14. [14. Testing y Control de Calidad (QA)](14-Testing-y-QA)
15. [15. Deployment e Infraestructura](15-Deployment-e-Infraestructura)
16. [16. Git y Metodología de Trabajo](16-Git-y-Metodologia-de-Trabajo)
17. [17. Decisiones Técnicas (ADR)](17-Decisiones-Tecnicas-ADR)
18. [18. Problemas Conocidos y Limitaciones](18-Problemas-Conocidos-y-Limitaciones)
19. [19. Roadmap del Proyecto](19-Roadmap)
20. [20. Manual de Usuario y Colección Bruno](20-Manual-de-Usuario-y-Coleccion-Bruno)