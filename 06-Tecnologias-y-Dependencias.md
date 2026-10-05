# 06. Tecnologías y Dependencias

## Metadatos de la Documentación
- **Qué información contiene:** Inventario de dependencias actualizado tras la integración de Bcrypt y Bruno.
- **Qué información ya tenemos:** Archivo `package.json` y manifiesto `bruno/bruno.json`.
- **Qué información falta:** Dependencias del futuro frontend [POR DEFINIR].
- **Qué documentar más adelante:** Librerías añadidas en migraciones a bases de datos en la nube.

---

## 1. Dependencias de Producción (`dependencies`)

| Dependencia | Versión | Rol y Justificación |
| :--- | :--- | :--- |
| `express` | `^5.2.1` | Framework web con soporte nativo de promesas y errores asíncronos. |
| `bcrypt` | `^6.0.0` | Algoritmo estándar para hash adaptativo de contraseñas con sal (HU11). |
| `@prisma/client` | `^6.19.3` | Cliente de consultas tipadas para SQLite. |
| `cors` | `^2.8.6` | Control y filtrado de orígenes cruzados con whitelist (HU17). |
| `dotenv` | `^17.4.2` | Carga de variables de entorno desde el archivo `.env`. |

## 2. Dependencias de Desarrollo (`devDependencies`)

| Dependencia | Versión | Rol |
| :--- | :--- | :--- |
| `typescript` | `^5.9.3` | Compilador del lenguaje TypeScript. |
| `tsx` | `^4.23.13` | Ejecución en caliente en desarrollo (`tsx watch`). |
| `prisma` | `^6.19.3` | CLI para migraciones e introspección de base de datos. |
| `vitest` | `^5.0.1` | Runner de pruebas compatible con ESM y TypeScript. |
| `supertest` | `^7.2.2` | Emulación de llamadas HTTP para pruebas de integración. |
| `@vitest/coverage-v8` | `^5.0.2` | Motor de cálculo de cobertura de código. |
| `eslint` / `typescript-eslint` | `^10.11.0` / `^8.71.0` | Linter y verificación de calidad de código. |
| Tipos (`@types/*`) | Varias | Definiciones de tipos para Bcrypt, Express, Node, Supertest y CORS. |

## 3. Herramientas de Prueba y Documentación de API
- **Bruno (v1):** Colección de requests almacenada en texto plano dentro de la carpeta `bruno/`, permitiendo control de versiones en Git y pruebas de endpoints sin dependencias de servicios externos.