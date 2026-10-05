# 09. Backend y Catálogo de API

## Metadatos de la Documentación
- **Qué información contiene:** Contratos actualizados de endpoints, verbos HTTP, esquemas de entrada y salida, cabeceras y códigos de respuesta.
- **Qué información ya tenemos:** Código fuente y colección de Bruno en `bruno/`.
- **Qué información falta:** Documentación OpenAPI/Swagger [POR DEFINIR].
- **Qué documentar más adelante:** Versionado v2 de endpoints si se modifica la API.

---

## 1. Salud del Sistema

### `GET /api/health`
- **Autenticación:** No requerida.
- **Respuesta (200 OK):**
```json
{
  "status": "ok",
  "message": "Repar-Tir API en funcionamiento"
}
```

---

## 2. Autenticación y Sesiones

### `POST /api/auth/register`
- **Autenticación:** No requerida.
- **Cuerpo (JSON):**
```json
{
  "username": "operadorTaller",
  "email": "operador@repar-tir.com",
  "password": "PasswordSegura123"
}
```
- **Respuestas:**
  - `201 Created`: Usuario creado sin exponer datos sensibles.
  - `400 Bad Request`: Datos faltantes, email inválido o contraseña menor a 6 caracteres.
  - `409 Conflict`: Correo o username ya registrado.

### `POST /api/auth/login`
- **Protección:** Limitado a 5 intentos / 15 min (`loginRateLimiter`).
- **Cuerpo (JSON):** (Acepta `email` o `username`)
```json
{
  "email": "operador@repar-tir.com",
  "password": "PasswordSegura123"
}
```
- **Respuestas:**
  - `200 OK`:
    ```json
    {
      "message": "Inicio de sesión exitoso",
      "user": { "id": "...", "username": "operadorTaller", "email": "operador@repar-tir.com", "createdAt": "..." },
      "token": "eyJhbGciOiJIUzI1Ni...",
      "accessToken": "eyJhbGciOiJIUzI1Ni...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
    ```
  - `401 Unauthorized`: Credenciales inválidas.
  - `429 Too Many Requests`: Excedido el límite de intentos de login.

### `POST /refresh` (o `POST /api/refresh`)
- **Cuerpo (JSON):**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```
- **Respuestas:**
  - `200 OK`: `{ "message": "Token renovado exitosamente", "accessToken": "...", "token": "..." }`
  - `400 Bad Request`: Token no provisto.
  - `401 Unauthorized`: Token expirado o con firma alterada.
  - `403 Forbidden`: Token revocado.

---

## 3. Gestión de Listas

*Todos los endpoints requieren:* `Authorization: Bearer <access_token>`

### `POST /api/lists`
- **Cuerpo (JSON):** `{ "title": "Repuestos de Frenos y Embrague" }`
- **Respuestas:**
  - `201 Created`: Objeto de lista creado con ID y timestamps.
  - `400 Bad Request`: Título vacío, mayor a 255 caracteres o ataque detectado por el middleware de sanitización.
  - `401 Unauthorized`: Token ausente o inválido.

### `POST /api/lists/search`
- **Cuerpo (JSON):** `{ "search": "Frenos", "page": 1, "limit": 10 }`
- **Respuestas:**
  - `200 OK`: `{ "lists": [...], "pagination": { "total": 1, "page": 1, "limit": 10 } }`
  - `400 Bad Request`: Parámetros de paginación inválidos.

### `PUT /api/lists/:id`
- **Parámetro URL:** `:id` (UUID de la lista).
- **Cuerpo (JSON):** `{ "title": "Repuestos de Frenos Actualizados" }`
- **Respuestas:**
  - `200 OK`: Lista actualizada.
  - `403 Forbidden`: Intento de modificar lista de otro usuario (Anti-IDOR).
  - `404 Not Found`: Lista no encontrada.

### `DELETE /api/lists/:id`
- **Parámetro URL:** `:id` (UUID de la lista).
- **Respuestas:**
  - `200 OK`: `{ "message": "Lista eliminada correctamente" }`
  - `403 Forbidden`: Intento de eliminar lista de otro usuario (Anti-IDOR).
  - `404 Not Found`: Lista no encontrada.