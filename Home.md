# 🏛️ Documentación Oficial de Repar-Tir

![Node.js](https://img.shields.io/badge/Node.js-20.x%20%7C%2022.x-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5.2.1-000000?style=flat-square&logo=express&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-AuthService-244c5a?style=flat-square&logo=google&logoColor=white)
![Bcrypt](https://img.shields.io/badge/Bcrypt-6.0.0-4A154B?style=flat-square&logo=letsencrypt&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6.19.3-2D3748?style=flat-square&logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-96%20Tests-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![Bruno](https://img.shields.io/badge/Bruno-Collection-FF6C37?style=flat-square)

Bienvenido al centro de documentación técnica y funcional de **Repar-Tir**. Este espacio centraliza la arquitectura, modelos de datos, seguridad, catálogo de endpoints, microservicio gRPC, interfaz frontend y guías operativas del proyecto.

---

## 📌 Estado del Proyecto: 🟢 100% Implementado y Probado (HU01 a HU41)

El sistema cuenta con las **41 Historias de Usuario (HU01 a HU41)** completamente desarrolladas, probadas e integradas. Incorpora:
- **Autenticación Dual y gRPC (HU41):** Inicio de sesión tradicional con Bcrypt/JWT y **OAuth 2.0 con Google** desacoplado mediante un microservicio gRPC (`src/grpc/auth.grpc.ts`, puerto `50051`) con vinculación automática de cuentas.
- **Gestión de Gastos y Reparto Dinámico (HU32, HU33, HU40):** Modelado de ítems con unidades de medida (`u.`, `kg`, `g`, `L`, `ml`, `pack`, `doc.`), cantidades decimales continuas (`1.5`, etc.), cálculo proporcional de subtotales y cálculo de gasto por persona condicionado a la confirmación de la lista.
- **Papelera de Reciclaje (Soft Delete) y Limpieza (HU34, HU35, HU40):** Envío directo a papelera mediante botón unificado de eliminación, retención automática con cuenta regresiva de 30 días, vaciado inmediato definitivo (`Limpiar Papelera`), borrado permanente individual y restauración activa.
- **Seguridad Perimetral y Anti-IDOR:** Control de acceso JWT con Refresh Tokens, Bcrypt (10 salt rounds), sanitización contra inyecciones y rate limiting multicapa.
- **Máquina de Estados e Idempotencia:** Flujo estricto `BORRADOR ➔ CONFIRMADA ➔ ELIMINADA` y deduplicación con `Idempotency-Key`.
- **Procesamiento Asíncrono y SSE:** Worker Threads en segundo plano y canal de eventos Server-Sent Events.
- **Interfaz Web Frontend en `/app`:** Panel visual interactivo con diseño oscuro glassmorphism, modales personalizados, notificaciones flotantes (toasts), botón oficial Google Identity Services y pestañas con iluminación mutuamente excluyente.
- **Suite Modularizada de Pruebas:** 96 pruebas de integración y unitarias automatizadas distribuidas en 8 suites temáticas en Vitest.

---

## 🗺️ Mapa de Navegación Temático

La documentación está organizada en **5 áreas clave**:

### 📁 1. Fundamentos y Reglas del Sistema
Bases conceptuales, objetivos y normativas del dominio.
- 📄 [01. Inicio / Introducción](01-Inicio.md): Propósito del proyecto, alcance y visión general.
- 📄 [02. Descripción General y Alcance](02-Descripcion-General-y-Alcance.md): Problema que resuelve, límites funcionales y actores.
- 📄 [03. Requerimientos del Sistema (RF y RNF)](03-Requerimientos-del-Sistema.md): Matriz completa de requerimientos funcionales y no funcionales.
- 📄 [04. Reglas de Negocio](04-Reglas-de-Negocio.md): Fórmulas de prorrateo, unidades/fracciones, papelera de 30 días, vaciado anticipado y anti-IDOR.

### 📁 2. Arquitectura, Datos y Diseño
Estructura técnica, persistencia y decisiones de ingeniería.
- 📄 [05. Arquitectura del Sistema](05-Arquitectura-del-Sistema.md): Capa de servicios (`ListService`, `SseService`), microservicio gRPC (`AuthService`), modelos, controladores y Worker Threads.
- 📄 [06. Tecnologías y Dependencias](06-Tecnologias-y-Dependencias.md): Stack tecnológico justificado de producción y desarrollo (`@grpc/grpc-js`, `google-auth-library`, etc.).
- 📄 [07. Estructura del Proyecto](07-Estructura-del-Proyecto.md): Árbol de carpetas actualizado con `src/grpc/`, `src/proto/`, frontend, servicios y colecciones.
- 📄 [08. Base de Datos y Modelo de Datos](08-Base-de-Datos-y-Modelos.md): Diagrama Entidad-Relación (ER), modelos `User` (con `googleId`), `List` y `ListItem` (con `quantity` decimal y `unit`).
- 📄 [17. Decisiones Técnicas (ADR)](17-Decisiones-Tecnicas-ADR.md): Registro de decisiones de arquitectura (Express 5, Bcrypt, Prisma, Soft Delete, Bruno, gRPC, Toasts, Unidades variables).

### 📁 3. API, Endpoints y Frontend
Contratos de comunicación, interfaz de usuario y flujos de negocio.
- 📄 [09. Backend y Catálogo de API](09-Backend-y-Catalogo-API.md): Contratos REST y gRPC de autenticación Google, ítems, papelera, estados, eventos SSE y sesiones.
- 📄 [10. Frontend](10-Frontend.md): Interfaz web en `/app`, controles en tiempo real, Google Sign-In, modales oscuros, unidades de medida y papelera interactiva.
- 📄 [13. Flujos Principales del Sistema](13-Flujos-Principales-del-Sistema.md): Diagramas de secuencia Mermaid (Cálculo de gastos, Papelera/Restore, Login tradicional y Google gRPC, Anti-IDOR).

### 📁 4. Seguridad en Profundidad
Criptografía, control de acceso y blindaje perimetral.
- 📄 [11. Autenticación, Autorización y Seguridad](11-Autenticacion-Autorizacion-y-Seguridad.md): Cifrado Bcrypt, OAuth 2.0 con Google vía gRPC, JWT, Refresh Tokens, sanitización (SQLi, NoSQLi, XSS) y Rate Limiting.
- 📄 [12. Roles y Permisos (RBAC)](12-Roles-y-Permisos.md): Middleware factoría `requireRole` y política de propiedad de recursos.

### 📁 5. Calidad, Operaciones y Puesta en Marcha
Pruebas, CI/CD, metodologías y manuales prácticos.
- 📄 [14. Testing y Control de Calidad (QA)](14-Testing-y-QA.md): Suite modular de 96 pruebas automatizadas con Vitest y Supertest en 8 archivos de test.
- 📄 [15. Deployment e Infraestructura](15-Deployment-e-Infraestructura.md): Pipeline de CI, Dockerfile multi-stage, Docker Compose y Render.
- 📄 [16. Git y Metodología de Trabajo](16-Git-y-Metodologia-de-Trabajo.md): Trazabilidad de las 41 Historias de Usuario (HU01 - HU41).
- 📄 [18. Problemas Conocidos y Limitaciones](18-Problemas-Conocidos-y-Limitaciones.md): Deuda técnica y resolución de limitaciones anteriores.
- 📄 [19. Roadmap del Proyecto](19-Roadmap.md): Cronología consolidada de las fases y funcionalidades completadas (Fase 1 a Fase 5).
- 📄 [20. Manual de Usuario y Colección Bruno](20-Manual-de-Usuario-y-Coleccion-Bruno.md): Guía de uso de la interfaz web, login con Google y colecciones de Bruno.
