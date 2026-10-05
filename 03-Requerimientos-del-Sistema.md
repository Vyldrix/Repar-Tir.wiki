# 03. Requerimientos del Sistema (RF y RNF)

## Metadatos de la Documentación
- **Qué información contiene:** Especificación formal de los Requerimientos Funcionales y No Funcionales verificados en el código tras integrar las 20 historias de usuario.
- **Qué información ya tenemos:** Código fuente y aserciones de `tests/app.test.ts`.
- **Qué información falta:** Criterios de concurrencia masiva en la nube (>10.000 req/s) [POR DEFINIR].
- **Qué documentar más adelante:** Métricas de rendimiento con bases de datos en clúster.

---

## 1. Requerimientos Funcionales (RF)

| ID | Requerimiento | Estado | Código de Referencia |
| :--- | :--- | :---: | :--- |
| **RF-01** | Registro de usuarios con username, email y contraseña cifrada con Bcrypt. | 🟢 | `AuthController.register` |
| **RF-02** | Validación de unicidad de username y email en base de datos. | 🟢 | `UserModel.findByEmail`, `findByUsername` |
| **RF-03** | Inicio de sesión mediante email o username y contraseña. | 🟢 | `AuthController.login` |
| **RF-04** | Emisión simultánea de Access Token JWT y Refresh Token de larga duración. | 🟢 | `AuthController.login` |
| **RF-05** | Renovación de credenciales mediante el endpoint `/refresh`. | 🟢 | `AuthController.refresh` |
| **RF-06** | Revocación explícita de refresh tokens. | 🟢 | `AuthController.revoke` |
| **RF-07** | Creación de listas vinculadas automáticamente al usuario autenticado. | 🟢 | `ListController.create` |
| **RF-08** | Edición de título de listas validando la pertenencia del recurso. | 🟢 | `ListController.update` |
| **RF-09** | Eliminación de listas validando la propiedad del recurso. | 🟢 | `ListController.delete` |
| **RF-10** | Búsqueda de listas por texto con soporte de paginación (`page`, `limit`). | 🟢 | `ListController.search` |
| **RF-11** | Verificación pública del estado de salud de la API. | 🟢 | `GET /api/health` |
| **RF-12** | Soporte de colección ejecutable para pruebas de endpoints. | 🟢 | Colección Bruno en `bruno/` |

## 2. Requerimientos No Funcionales (RNF)

| ID | Categoría | Criterio de Aceptación | Estado |
| :--- | :--- | :--- | :---: |
| **RNF-01** | **Criptografía** | Contraseñas procesadas con Bcrypt (costo 10) y soporte retrocompatible con PBKDF2. | 🟢 |
| **RNF-02** | **Transporte Seguro** | Envío obligatorio de cabeceras HSTS (`max-age=31536000`), `nosniff` y `DENY`. | 🟢 |
| **RNF-03** | **Anti-Fuerza Bruta** | Límite de 5 intentos cada 15 min en login por IP o cuenta, con extensión de bloqueo ante persistencia. | 🟢 |
| **RNF-04** | **Límite General** | Control de tasa global de 100 req/min por IP. | 🟢 |
| **RNF-05** | **Sanitización** | Rechazo de patrones SQLi, NoSQLi, caracteres nulos y polución de prototipos; escape de HTML. | 🟢 |
| **RNF-06** | **Control CORS** | Admisión exclusiva de orígenes listados en whitelist; rechazo de accesos no autorizados. | 🟢 |
| **RNF-07** | **Integridad Referencial** | Borrado en cascada (`onDelete: Cascade`) al eliminar usuarios. | 🟢 |
| **RNF-08** | **Tiempos de Respuesta** | Respuestas resueltas en latencias inferiores a 200 ms. | 🟢 |