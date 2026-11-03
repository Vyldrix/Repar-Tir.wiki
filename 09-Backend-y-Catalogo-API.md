# 09. Backend y Catálogo de API

## Metadatos de la Documentación
- **Qué información contiene:** Contratos actualizados de endpoints REST y llamadas gRPC, esquemas de entrada y salida, cabeceras, parámetros de query y códigos de respuesta.
- **Qué información ya tenemos:** Código fuente y colecciones actualizadas en `bruno/`.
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
  - `400 Bad Request`: Datos faltantes o contraseña menor a 6 caracteres.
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
  - `429 Too Many Requests`: Excedido el límite de intentos de login.

### `POST /api/auth/google` (HU41)
- **Autenticación:** No requerida.
- **Mecanismo:** Desacoplado vía microservicio gRPC en `127.0.0.1:50051`.
- **Cuerpo (JSON):**
```json
{
  "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6Ij..."
}
```
- **Respuestas:**
  - `200 OK`: Credenciales emitidas con tokens JWT y objeto `user`. Si el usuario no existía, se aprovisiona automáticamente; si existía con el mismo email, se vincula `googleId`.
  - `400 Bad Request`: `idToken` no proporcionado.
  - `401 Unauthorized`: Token de Google inválido, expirado o con firma incorrecta.
  - `500 Internal Server Error`: Fallo de comunicación con el servicio gRPC.

### `GET /api/auth/google/config` (HU41)
- **Autenticación:** No requerida.
- **Respuesta (200 OK):**
```json
{
  "clientId": "686008324424-l1gquh6hft7u8g6tq0i9bkvvkr4d0f7s.apps.googleusercontent.com"
}
```

### `POST /refresh` (o `POST /api/refresh`)
- **Cuerpo (JSON):** `{ "refreshToken": "..." }`
- **Respuestas:**
  - `200 OK`: `{ "message": "Token renovado exitosamente", "accessToken": "...", "token": "..." }`
  - `403 Forbidden`: Refresh token revocado o inexistente.

### `POST /api/auth/logout` (HU25, HU27)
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
    { "name": "Costilla", "price": 15000, "quantity": 2.5, "unit": "kg" },
    { "name": "Gaseosas", "price": 3000, "quantity": 3, "unit": "u." }
  ]
}
```
- **Respuestas:**
  - `201 Created`: Lista creada en estado `BORRADOR` con `totalAmount` calculado. `amountPerPerson` figurará como 0 o pendiente hasta ser confirmada.
  - `200 OK`: Si se repite con la misma `Idempotency-Key` (idempotencia garantizada).
  - `400 Bad Request`: Título ausente/vacío o `participantsCount < 1`.

### `GET /api/lists/:id`
- **Respuestas:**
  - `200 OK`: Retorna la lista con `items`, `totalAmount`, `amountPerPerson` (computado si está `CONFIRMADA`), `status` y `participantsCount`.
  - `403 Forbidden`: Lista perteneciente a otro usuario (Anti-IDOR).
  - `404 Not Found`: Lista no encontrada o en papelera.

### `PUT /api/lists/:id`
- **Cuerpo (JSON):** `{ "title": "Asado Familiar", "participantsCount": 5 }`
- **Respuestas:**
  - `200 OK`: Lista actualizada con recálculo automático de subtotales y gastos.
  - `403 Forbidden`: Anti-IDOR.

### `POST /api/lists/search`
- **Cuerpo (JSON):** `{ "search": "Asado", "page": 1, "limit": 10 }`
- **Respuestas:**
  - `200 OK`: `{ "lists": [...], "pagination": { "total": 1, "page": 1, "limit": 10 } }` *(excluye automáticamente listas en la papelera)*.

### `PATCH /api/lists/:id/status`
- **Cuerpo (JSON):** `{ "status": "CONFIRMADA" }`
- **Respuestas:**
  - `200 OK`: Estado actualizado. Si transiciona a `CONFIRMADA`, se computa el gasto por participante y se dispara el balanceo en segundo plano vía Worker Thread.
  - `400 Bad Request`: Transición de estado prohibida (ej. `ELIMINADA ➔ BORRADOR`).

### `GET /api/lists/:id/events`
- **Respuesta:** Canal streaming Server-Sent Events (`text/event-stream`) con eventos `connected` y `list_processed`.

---

## 4. Gestión de Ítems Individuales y Unidades Variables (HU33, HU40)

*Requieren:* `Authorization: Bearer <access_token>`

### `POST /api/lists/:id/items`
- **Cuerpo (JSON):**
```json
{
  "name": "Queso Roquefort",
  "price": 8000,
  "quantity": 250,
  "unit": "g"
}
```
- **Respuestas:**
  - `201 Created`: Ítem agregado; para `unit: "g"` o `unit: "ml"` el subtotal se computa como $8000 \times (250 / 1000) = 2000$. Devuelve la lista con totales actualizados.
  - `400 Bad Request`: Nombre vacío, `price < 0` o `quantity <= 0`.
  - `403 Forbidden`: Anti-IDOR.

### `PUT /api/lists/:id/items/:itemId`
- **Cuerpo (JSON):**
```json
{
  "name": "Queso Roquefort",
  "price": 8500,
  "quantity": 300,
  "unit": "g"
}
```
- **Respuestas:**
  - `200 OK`: Ítem actualizado y totales recalculados.
  - `404 Not Found`: Ítem o lista no encontrada.

### `DELETE /api/lists/:id/items/:itemId`
- **Respuestas:**
  - `200 OK`: Ítem eliminado de la base de datos y totales recalculados.

---

## 5. Papelera de Reciclaje, Vaciado Inmediato y Purga (HU34, HU35, HU40)

*Requieren:* `Authorization: Bearer <access_token>`

### `DELETE /api/lists/:id` (Soft Delete Unificado)
- **Comportamiento por defecto:** Marca la lista con `deletedAt = now()` y `status = 'ELIMINADA'` enviándola a la papelera.
- **Parámetro permanente:** Si se incluye `?permanent=true` (`DELETE /api/lists/:id?permanent=true`), destruye físicamente la lista y sus ítems en cascada.
- **Respuestas:**
  - `200 OK`: `{ "message": "Lista eliminada correctamente y enviada a la papelera" }` (o destruida permanentemente si `permanent=true`).
  - `404 Not Found`: Si la lista no existe o ya fue purgada.

### `GET /api/lists/trash`
- **Respuestas:**
  - `200 OK`: Arreglo de listas en papelera del usuario con cuenta regresiva de retención de 30 días:
    ```json
    [
      {
        "id": "bd1a6133-06d1-443b-ab71-997601b5b8de",
        "title": "Asado con los pibes",
        "deletedAt": "2026-11-03T04:05:26.000Z",
        "daysInTrash": 0,
        "daysRemaining": 30,
        "totalAmount": 81000,
        "amountPerPerson": 27000
      }
    ]
    ```

### `POST /api/lists/:id/restore`
- **Efecto:** Restablece `deletedAt = null` y estado a `BORRADOR`, devolviéndola al panel de listas activas.
- **Respuestas:**
  - `200 OK`: Lista restaurada exitosamente.
  - `400 Bad Request`: Si la lista no estaba en la papelera.
  - `404 Not Found`: Si la lista fue purgada o eliminada definitivamente.
  - `403 Forbidden`: Anti-IDOR.

### `DELETE /api/lists/trash/purge?days=30` o `?days=0` (HU35, HU40)
- **Parámetro `days`:**
  - `days=30` (por defecto): Purga física de listas con más de 30 días en papelera.
  - `days=0`: **Vaciado manual inmediato** de toda la papelera del usuario sin esperar los 30 días.
- **Respuestas:**
  - `200 OK`: `{ "message": "Purga completada...", "purgedCount": 3 }`
