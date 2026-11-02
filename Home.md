# 🏛️ Documentación Oficial de Repar-Tir

![Node.js](https://img.shields.io/badge/Node.js-20.x%20%7C%2022.x-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5.2.1-000000?style=flat-square&logo=express&logoColor=white)
![Bcrypt](https://img.shields.io/badge/Bcrypt-6.0.0-4A154B?style=flat-square&logo=letsencrypt&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6.19.3-2D3748?style=flat-square&logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-5.0.2-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![Bruno](https://img.shields.io/badge/Bruno-Collection-FF6C37?style=flat-square)

Bienvenido al centro de documentación técnica y funcional de **Repar-Tir**. Este espacio centraliza la arquitectura, modelos de datos, concurrencia y paralelismo, seguridad, catálogo de endpoints, interfaz frontend y guías operativas del proyecto.

---

## 📌 Estado del Proyecto: 🟢 100% Implementado y Probado (HU01 a HU40)

El sistema cuenta con las **40 Historias de Usuario (HU01 a HU40)** completamente desarrolladas, probadas e integradas. Incorpora:
- **Gestión de Gastos y Reparto:** Modelado de ítems con precios y cantidades, conteo de personas y cálculo automático del gasto consolidado y costo por persona.
- **Papelera de Reciclaje (Soft Delete):** Mover a papelera, retención con cuenta regresiva de 30 días, recuperación/restauración de listas y purga automática periódica.
- **Seguridad Perimetral y Anti-IDOR:** Control de acceso JWT con Refresh Tokens, Bcrypt, sanitización contra inyecciones y rate limiting multicapa.
- **Máquina de Estados e Idempotencia:** Flujo estricto `BORRADOR ➔ CONFIRMADA ➔ ELIMINADA` y deduplicación concurrente con `Idempotency-Key`.
- **Procesamiento Asíncrono, Concurrencia y Paralelismo:** Worker Threads en segundo plano (`node:worker_threads`), bloqueo en vuelo (`inFlightCreations`) y canal de eventos Server-Sent Events (SSE).
- **Interfaz Web Frontend en `/app` (HU30, HU36 y HU40):** Diseño oscuro (*Tailwind CSS + Glassmorphism*), modales personalizados de edición (`#customModal`), notificaciones flotantes (*Toasts*), buscador reactivo y papelera interactiva.
- **Suite de Pruebas Modularizada y Contenerización Docker (HU29, HU38 y HU39):** Dockerfile multi-stage, Docker Compose y **85 pruebas automatizadas distribuidas en 7 suites modulares**.

---

## 🗺️ Mapa de Navegación Temático

La documentación está organizada en **5 áreas clave**:

### 📁 1. Fundamentos y Reglas del Sistema
Bases conceptuales, objetivos y normativas del dominio.
- 📄 [01. Inicio / Introducción](01-Inicio.md): Propósito del proyecto, alcance y visión general.
- 📄 [02. Descripción General y Alcance](02-Descripcion-General-y-Alcance.md): Problema que resuelve, límites funcionales y actores.
- 📄 [03. Requerimientos del Sistema (RF y RNF)](03-Requerimientos-del-Sistema.md): Matriz completa de requerimientos funcionales y no funcionales.
- 📄 [04. Reglas de Negocio](04-Reglas-de-Negocio.md): Fórmulas de prorrateo, papelera de 30 días, unicidad y anti-IDOR.

### 📁 2. Arquitectura, Datos y Diseño
Estructura técnica, persistencia y decisiones de ingeniería.
- 📄 [05. Arquitectura del Sistema](05-Arquitectura-del-Sistema.md): Capa de servicios (`ListService`, `SseService`), concurrencia, paralelismo y Worker Threads.
- 📄 [06. Tecnologías y Dependencias](06-Tecnologias-y-Dependencias.md): Stack tecnológico justificado de producción y desarrollo.
- 📄 [07. Estructura del Proyecto](07-Estructura-del-Proyecto.md): Árbol de carpetas actualizado con suites modulares de testing, frontend y servicios.
- 📄 [08. Base de Datos y Modelo de Datos](08-Base-de-Datos-y-Modelos.md): Diagrama Entidad-Relación (ER), modelos `User`, `List` y `ListItem`.
- 📄 [17. Decisiones Técnicas (ADR)](17-Decisiones-Tecnicas-ADR.md): Registro de decisiones de arquitectura (Express 5, Bcrypt, Prisma, Soft Delete, Bruno).

### 📁 3. API, Endpoints y Frontend
Contratos de comunicación, interfaz de usuario y flujos de negocio.
- 📄 [09. Backend y Catálogo de API](09-Backend-y-Catalogo-API.md): Contratos REST de ítems, papelera, estados, eventos SSE y autenticación.
- 📄 [10. Frontend](10-Frontend.md): Interfaz web en `/app`, modales oscuros, notificaciones Toast, buscador en vivo y papelera interactiva.
- 📄 [13. Flujos Principales del Sistema](13-Flujos-Principales-del-Sistema.md): Diagramas de secuencia Mermaid (Cálculo de gastos, Papelera/Restore, Login, Anti-IDOR).

### 📁 4. Seguridad en Profundidad
Criptografía, control de acceso y blindaje perimetral.
- 📄 [11. Autenticación, Autorización y Seguridad](11-Autenticacion-Autorizacion-y-Seguridad.md): Cifrado Bcrypt, JWT, Refresh Tokens, sanitización (SQLi, NoSQLi, XSS) y Rate Limiting.
- 📄 [12. Roles y Permisos (RBAC)](12-Roles-y-Permisos.md): Middleware factoría `requireRole` y política de propiedad de recursos.

### 📁 5. Calidad, Operaciones y Puesta en Marcha
Pruebas, CI/CD, metodologías y manuales prácticos.
- 📄 [14. Testing y Control de Calidad (QA)](14-Testing-y-QA.md): Suite modular de 85 pruebas automatizadas con Vitest, Supertest y Stryker.
- 📄 [15. Deployment e Infraestructura](15-Deployment-e-Infraestructura.md): Pipeline de CI, Dockerfile multi-stage, Docker Compose y Render.
- 📄 [16. Git y Metodología de Trabajo](16-Git-y-Metodologia-de-Trabajo.md): Trazabilidad de las 40 Historias de Usuario (HU01 - HU40).
- 📄 [18. Problemas Conocidos y Limitaciones](18-Problemas-Conocidos-y-Limitaciones.md): Deuda técnica y resolución del modelado de ítems.
- 📄 [19. Roadmap del Proyecto](19-Roadmap.md): Cronología consolidada de las fases y funcionalidades completadas.
- 📄 [20. Manual de Usuario y Colección Bruno](20-Manual-de-Usuario-y-Coleccion-Bruno.md): Guía de uso de la interfaz web y colecciones de Bruno.
