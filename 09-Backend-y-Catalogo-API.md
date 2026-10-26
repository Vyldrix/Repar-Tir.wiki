# 09. Backend y Catálogo de API

## Metadatos de la Documentación
- **Qué información contiene:** Contratos actualizados de endpoints, verbos HTTP, esquemas de entrada y salida, cabeceras, parámetros y códigos de respuesta.
- **Qué información ya tenemos:** Código fuente y colecciones completas en `bruno/`.
- **Qué información falta:** Especificación OpenAPI/Swagger [Fase futura].
- **Qué documentar más adelante:** Nuevos endpoints de exportación (PDF/Excel) si se implementan.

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
  "username": "lautaro_dev",
  "email": "lautaro@repar-tir.com",
  "password": "PasswordSegura123"
}
```
- **Respuestas:**
  - `201 Created`: Usuario creado sin exponer datos sensibles.
  - `400 Bad Request`: Datos faltantes o inválidos.
  - `409 Conflict`: Correo o username ya registrado.

### `POST /api/auth/login`
- **Protección:** Limitado a 5 intentos / 15 min (`loginRateLimiter`).
- **Cuerpo (JSON):** (Acepta `email` o `username`)
```json
{
  "email": "lautaro@repar-tir.com",
  "password": "PasswordSegura123"
}
```
- **Respuestas:**
  - `200 OK`: Retorna `token`, `accessToken`, `refreshToken` y objeto público `user`.
  - `401 Unauthorized`: Credenciales inválidas.
  - `429 Too Many Requests`: Excedido el límite de intentos.

### `POST /refresh` (o `POST /api/refresh`)
- **Cuerpo (JSON):** `{ "refreshToken": "..." }`
- **Respuestas:**
  - `200 OK`: `{ "message": "Token renovado exitosamente", "accessToken": "...", "token": "..." }`
  - `403 Forbidden`: Refresh token revocado.

### `POST /api/auth/logout` (HU27)
- **Cabeceras:** `Authorization: Bearer <token>`
- **Cuerpo (JSON):** `{ "refreshToken": "..." }`
- **Respuestas:**
  - `200 OK`: `{ "message": "Sesión cerrada y refresh token revocado correctamente" }`

---

## 3. Gestión de Listas, Participantes y Gastos

*Todos los endpoints siguientes requieren:* `Authorization: Bearer <access_token>`

### `POST /api/lists`
- **Cabeceras opcionales:** `Idempotency-Key: <clave_unica>`
- **Cuerpo (JSON):**
```json
{
  "title": "Asado Fin de Semana",
  "participantsCount": 4,
  "items": [
    { "name": "Carne Vacuna", "price": 20000, "quantity": 1 },
    { "name": "Bebidas", "price": 4000, "quantity": 2 }
  ]
}
```
- **Respuestas:**
  - `201 Created`: Lista creada con `totalAmount` (28000) y `amountPerPerson` (7000).
  - `200 OK`: Si se repite con la misma `Idempotency-Key` (idempotencia garantizada).
  - `400 Bad Request`: Título ausente/vacío o `participantsCount < 1`.

### `GET /api/lists/:id` (HU33)
- **Respuestas:**
  - `200 OK`: Retorna la lista completa con su arreglo `items`, `totalAmount`, `amountPerPerson`, `status` y `participantsCount`.
  - `403 Forbidden`: Lista ajena (Anti-IDOR).
  - `404 Not Found`: Lista no encontrada o en papelera.

### `PUT /api/lists/:id`
- **Cuerpo (JSON):** `{ "title": "Asado del Domingo", "participantsCount": 5 }`
- **Respuestas:**
  - `200 OK`: Lista actualizada con recálculo automático de `amountPerPerson`.
  - `403 Forbidden`: Lista ajena (Anti-IDOR).

### `POST /api/lists/search`
- **Cuerpo (JSON):** `{ "search": "Asado", "page": 1, "limit": 10 }`
- **Respuestas:**
  - `200 OK`: `{ "lists": [...], "pagination": { "total": 1, "page": 1, "limit": 10 } }` *(excluye automáticamente listas en la papelera)*.

### `PATCH /api/lists/:id/status` (HU24)
- **Cuerpo (JSON):** `{ "status": "CONFIRMADA" }`
- **Respuestas:**
  - `200 OK`: Estado actualizado. Si pasa a `CONFIRMADA`, dispara tarea en Worker Thread.
  - `400 Bad Request`: Transición prohibida (ej. `ELIMINADA ➔ BORRADOR`).

### `GET /api/lists/:id/events` (HU28)
- **Respuesta:** Canal streaming Server-Sent Events (`text/event-stream`) con eventos `connected` y `list_processed`.

---

## 4. Gestión de Ítems Individuales (HU33)

*Requieren:* `Authorization: Bearer <access_token>`

### `POST /api/lists/:id/items`
- **Cuerpo (JSON):** `{ "name": "Carbón", "price": 2500, "quantity": 2 }`
- **Respuestas:**
  - `201 Created`: Ítem agregado a la lista; devuelve la lista actualizada con nuevo `totalAmount` y `amountPerPerson`.
  - `400 Bad Request`: Nombre vacío, `price < 0` o `quantity < 1`.
  - `403 Forbidden`: Anti-IDOR.

### `PUT /api/lists/:id/items/:itemId`
- **Cuerpo (JSON):** `{ "price": 3000, "quantity": 3 }`
- **Respuestas:**
  - `200 OK`: Ítem actualizado y totales recalculados.
  - `404 Not Found`: Ítem o lista no encontrada.

### `DELETE /api/lists/:id/items/:itemId`
- **Respuestas:**
  - `200 OK`: Ítem eliminado de la base de datos y totales recalculados.

---

## 5. Papelera de Reciclaje y Purga de 30 Días (HU34 y HU35)

*Requieren:* `Authorization: Bearer <access_token>`

### `DELETE /api/lists/:id` (Soft Delete)
- **Efecto:** Marca la lista con `deletedAt = now()` sin destruirla.
- **Respuestas:**
  - `200 OK`: `{ "message": "Lista eliminada correctamente y enviada a la papelera" }`
  - `404 Not Found`: Si la lista no existe o ya estaba en la papelera.

### `GET /api/lists/trash` (HU34)
- **Respuestas:**
  - `200 OK`: Arreglo de listas en papelera del usuario, cada una con:
    ```json
    {
      "id": "...",
      "title": "Asado Fin de Semana",
      "deletedAt": "2026-10-25T20:00:00.000Z",
      "daysInTrash": 2,
      "daysRemaining": 28,
      "totalAmount": 28000,
      "amountPerPerson": 7000
    }
    ```

### `POST /api/lists/:id/restore` (HU34)
- **Efecto:** Restablece `deletedAt = null`, regresando la lista a las búsquedas activas.
- **Respuestas:**
  - `200 OK`: Lista restaurada exitosamente.
  - `400 Bad Request`: Si la lista no estaba en la papelera.
  - `403 Forbidden`: Anti-IDOR.

### `DELETE /api/lists/trash/purge?days=30` (HU35)
- **Efecto:** Purga física definitiva de todas las listas con más de 30 días en papelera.
- **Respuestas:**
  - `200 OK`: `{ "message": "Purga completada...", "purgedCount": 1 }`
