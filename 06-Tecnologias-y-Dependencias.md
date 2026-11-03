# 06. Tecnologías y Dependencias

## Metadatos de la Documentación
- **Qué información contiene:** Inventario de dependencias y tecnologías actualizado con Bcrypt, gRPC, Google Auth Library, Prisma y Bruno.
- **Qué información ya tenemos:** Archivo `package.json`, esquemas de Prisma, contratos protobuf y manifiesto `bruno/bruno.json`.
- **Qué información falta:** Dependencias de clientes móviles o cloud drivers [Fase futura].
- **Qué documentar más adelante:** Librerías añadidas en migraciones a bases de datos en la nube.

---

## 1. Dependencias de Producción (`dependencies`)

| Dependencia | Versión | Rol y Justificación |
| :--- | :--- | :--- |
| `express` | `^5.2.1` | Framework web rápido y minimalista con soporte nativo de promesas y errores asíncronos. |
| `bcrypt` | `^6.0.0` | Algoritmo estándar de la industria para hash adaptativo de contraseñas con sal (10 salt rounds). |
| `@grpc/grpc-js` | `^1.14.7` | Implementación pura de gRPC en TypeScript/JavaScript para comunicación RPC sobre HTTP/2. |
| `@grpc/proto-loader` | `^0.8.1` | Cargador dinámico de definiciones de contratos Protocol Buffers (`.proto`). |
| `google-auth-library` | `^11.3.2` | SDK oficial de Google para verificación criptográfica de tokens ID de Google OAuth 2.0. |
| `@prisma/client` | `^6.19.3` | ORM de consultas tipadas para SQLite con migraciones seguras y borrado en cascada. |
| `cors` | `^2.8.6` | Control y filtrado estricto de orígenes cruzados mediante whitelist configurable. |
| `dotenv` | `^17.4.2` | Carga de variables de entorno desde el archivo `.env`. |

## 2. Dependencias de Desarrollo (`devDependencies`)

| Dependencia | Versión | Rol |
| :--- | :--- | :--- |
| `typescript` | `^5.9.3` | Compilador y chequeador estático de tipos del lenguaje TypeScript. |
| `tsx` | `^4.23.13` | Ejecución en caliente en desarrollo (`tsx watch`). |
| `prisma` | `^6.19.3` | Herramienta CLI para migraciones, sincronización (`db push`) y generación de clientes. |
| `vitest` | `^5.0.1` | Runner de pruebas ultrarrápido compatible nativamente con ESM y TypeScript. |
| `supertest` | `^7.2.2` | Emulación de llamadas HTTP sin levantar sockets de red reales para pruebas de integración. |
| `@vitest/coverage-v8` | `^5.0.2` | Motor de cálculo de cobertura de código basado en el inspector V8. |
| `eslint` / `typescript-eslint` | `^10.11.0` / `^8.71.0` | Linter y verificación de calidad estática y estándares de código. |
| Tipos (`@types/*`) | Varias | Definiciones de tipos para Bcrypt, Express, Node, Supertest y CORS. |

## 3. Herramientas de Prueba y Documentación de API
- **Bruno (v1):** Colección declarativa de peticiones organizada en carpetas temáticas (`Auth/`, `Listas/`, `Items-y-Gastos/`, `Papelera/`), versionable en Git y ejecutable tanto desde la aplicación de escritorio como desde la CLI `bru run`.
- **Google Identity Services (GIS):** SDK cliente en frontend para autenticación federada con Google mediante botón oficial y flujo One Tap.
