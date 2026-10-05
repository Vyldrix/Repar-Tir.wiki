# 🏛️ Documentación Oficial de Repar-Tir

![Node.js](https://img.shields.io/badge/Node.js-20.x%20%7C%2022.x-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5.2.1-000000?style=flat-square&logo=express&logoColor=white)
![Bcrypt](https://img.shields.io/badge/Bcrypt-6.0.0-4A154B?style=flat-square&logo=letsencrypt&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6.19.3-2D3748?style=flat-square&logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-5.0.1-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Bruno](https://img.shields.io/badge/Bruno-Collection-FF6C37?style=flat-square)

Bienvenido al centro de documentación técnica y funcional de **Repar-Tir**. Este espacio centraliza la arquitectura, modelos de datos, seguridad, catálogo de endpoints y guías operativas del proyecto.

---

## 📌 Estado del Proyecto: 🟢 100% Backend Implementado

El sistema cuenta con las **20 Historias de Usuario (HU01 a HU20)** completamente desarrolladas, probadas e integradas en la rama principal. Incorpora seguridad perimetral, rotación de sesiones JWT con Refresh Tokens, control de acceso basado en roles (RBAC), mitigación de ataques OWASP y una suite de pruebas automatizadas y en Bruno.

---

## 🗺️ Mapa de Navegación Temático

Para facilitar la lectura y evitar la dispersión de información, la documentación está organizada en **5 áreas clave**:

### 📁 1. Fundamentos y Reglas del Sistema
Bases conceptuales, objetivos y normativas del dominio.
- 📄 [01. Inicio / Introducción](01-Inicio-Introduccion): Propósito del proyecto, alcance y visión general.
- 📄 [02. Descripción General y Alcance](02-Descripcion-General-y-Alcance): Problema que resuelve, límites funcionales y actores.
- 📄 [03. Requerimientos del Sistema (RF y RNF)](03-Requerimientos-del-Sistema): Matriz de requerimientos funcionales y no funcionales.
- 📄 [04. Reglas de Negocio](04-Reglas-de-Negocio): Políticas de unicidad, contraseñas, aislamiento anti-IDOR y validaciones.

### 📁 2. Arquitectura, Datos y Diseño
Estructura técnica, persistencia y decisiones de ingeniería.
- 📄 [05. Arquitectura del Sistema](05-Arquitectura-del-Sistema): Diagrama en capas, flujo de datos y responsabilidades de componentes.
- 📄 [06. Tecnologías y Dependencias](06-Tecnologias-y-Dependencias): Stack tecnológico justificado de producción y desarrollo.
- 📄 [07. Estructura del Proyecto](07-Estructura-del-Proyecto): Árbol de carpetas y descripción detallada de archivos.
- 📄 [08. Base de Datos y Modelo de Datos](08-Base-de-Datos-y-Modelos): Diagrama Entidad-Relación (ER), modelos Prisma, claves e índices.
- 📄 [17. Decisiones Técnicas (ADR)](17-Decisiones-Tecnicas-ADR): Registro de decisiones de arquitectura (Express 5, Bcrypt, Bruno, Vitest).

### 📁 3. API, Endpoints y Frontend
Contratos de comunicación, flujos dinámicos e integración con clientes.
- 📄 [09. Backend y Catálogo de API](09-Backend-y-Catalogo-API): Contratos REST de todos los endpoints, payloads JSON, cabeceras y códigos HTTP.
- 📄 [10. Frontend](10-Frontend): Estado actual, requerimientos para consumo de la API y puntos por definir.
- 📄 [13. Flujos Principales del Sistema](13-Flujos-Principales-del-Sistema): Diagramas de secuencia Mermaid (Login Bcrypt, Refresh Token, Anti-IDOR).

### 📁 4. Seguridad en Profundidad
Criptografía, control de acceso y blindaje perimetral.
- 📄 [11. Autenticación, Autorización y Seguridad](11-Autenticacion-Autorizacion-y-Seguridad): Cifrado Bcrypt, JWT, Refresh Tokens, sanitización (SQLi, NoSQLi, XSS) y Rate Limiting.
- 📄 [12. Roles y Permisos (RBAC)](12-Roles-y-Permisos): Middleware factoría `requireRole` y política de propiedad de recursos.

### 📁 5. Calidad, Operaciones y Puesta en Marcha
Pruebas, CI/CD, metodologías y manuales prácticos.
- 📄 [14. Testing y Control de Calidad (QA)](14-Testing-y-QA): Pruebas de integración con Vitest + Supertest y métricas de latencia.
- 📄 [15. Deployment e Infraestructura](15-Deployment-e-Infraestructura): Pipeline de GitHub Actions (CI) y consideraciones de despliegue.
- 📄 [16. Git y Metodología de Trabajo](16-Git-y-Metodologia-de-Trabajo): Flujo GitFlow por Historias de Usuario (HU01 - HU20) y equipo.
- 📄 [18. Problemas Conocidos y Limitaciones](18-Problemas-Conocidos-y-Limitaciones): Registro transparente de deuda técnica y cuellos de botella.
- 📄 [19. Roadmap del Proyecto](19-Roadmap): Cronología de funcionalidades implementadas y fases planificadas.
- 📄 [20. Manual de Usuario y Colección Bruno](20-Manual-de-Usuario-y-Coleccion-Bruno): Guía paso a paso para levantar el proyecto y usar la colección Bruno.

---

## 🧭 Rutas de Lectura Sugeridas

Según tu rol o necesidad, te recomendamos seguir estos itinerarios:

```text
┌────────────────────────────────────────────────────────────────────────┐
│ 🚀 Si eres nuevo en el proyecto / Evaluador:                           │
│ 1. [02. Descripción General] ➔ 2. [05. Arquitectura] ➔ 3. [20. Manual] │
└────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────┐
│ 💻 Si eres Desarrollador Frontend o vas a consumir la API:              │
│ 1. [09. Catálogo de API] ➔ 2. [11. Seguridad] ➔ 3. [20. Manual Bruno]   │
└────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────┐
│ 🛡️ Si estás auditando Seguridad o Calidad:                             │
│ 1. [11. Seguridad] ➔ 2. [12. Roles RBAC] ➔ 3. [14. Testing QA]         │
└────────────────────────────────────────────────────────────────────────┘
```