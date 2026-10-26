# 04. Reglas de Negocio

## Metadatos de la Documentación
- **Qué información contiene:** Políticas obligatorias, fórmulas matemáticas y restricciones de dominio verificadas en el sistema.
- **Qué información ya tenemos:** Validaciones codificadas en controladores, middlewares, servicios y modelos.
- **Qué información falta:** Reglas de pagos desiguales o propinas [Fase futura].
- **Qué documentar más adelante:** Reglas comerciales o monetización si aplica.

---

## RN-01: Identidad y Unicidad de Cuentas
- Cada cuenta de usuario debe tener un nombre de usuario y un correo electrónico únicos en el sistema.
- Intentos de duplicación devuelven código **HTTP 409 Conflict**.

## RN-02: Política Criptográfica de Contraseñas
- La contraseña debe contener un mínimo de 6 caracteres.
- Al persistirse, se aplica Bcrypt con factor de costo 10 (`BCRYPT_SALT_ROUNDS`).
- Las contraseñas en texto claro jamás se almacenan ni se devuelven en respuestas JSON.

## RN-03: Ciclo de Vida y Renovación de Sesiones
- El **Access Token** tiene una validez predeterminada de 1 hora (3600 segundos).
- El **Refresh Token** tiene una validez configurable de hasta 7 días (`REFRESH_TOKEN_EXPIRES_IN`).
- La renovación mediante `/refresh` requiere un token activo; tokens revocados son rechazados con **HTTP 403 Forbidden**.
- El endpoint `POST /api/auth/logout` invalida de forma inmediata el refresh token provisto.

## RN-04: Control de Propiedad y Mitigación Anti-IDOR
- Toda lista y todo ítem subordinado pertenece exclusivamente al usuario autenticado que lo creó (`userId`).
- Un usuario no puede leer, modificar, agregar ítems, enviar a papelera ni restaurar listas de otros usuarios.
- Todo intento de alterar recursos ajenos es denegado estrictamente con **HTTP 403 Forbidden**.
- Si el identificador solicitado no existe, se retorna **HTTP 404 Not Found**.

## RN-05: Reglas de Listas, Títulos y Participantes
- El título es obligatorio, no puede estar vacío y tiene una longitud máxima de 255 caracteres (`trim()`).
- La cantidad de participantes (`participantsCount`) debe ser un número entero mayor o igual a 1 (por defecto `1`).

## RN-06: Gestión de Ítems y Cálculo Automático de Gastos
- Cada ítem registrado en una lista debe poseer un nombre obligatorio no vacío (máximo 255 caracteres).
- El precio unitario (`price`) debe ser un valor numérico mayor o igual a 0.
- La cantidad (`quantity`) debe ser un número entero mayor o igual a 1.
- **Fórmulas matemáticas del sistema:**
  - Subtotal de cada ítem:  
    $$\text{subtotal} = \text{price} \times \text{quantity}$$
  - Total consolidado de la lista:  
    $$\text{totalAmount} = \sum_{i=1}^{n} \text{subtotal}_i$$
  - Gasto por participante:  
    $$\text{amountPerPerson} = \frac{\text{totalAmount}}{\text{participantsCount}}$$
  - Los cálculos se redondean con precisión de 2 decimales.

## RN-07: Ciclo de Vida de Papelera y Retención de 30 Días
- Al invocar `DELETE /api/lists/:id`, la lista no se destruye de la base de datos; pasa a la **Papelera de Reciclaje** asignando la marca temporal actual en `deletedAt` (**Soft Delete**).
- Las listas en la papelera quedan excluidas de las búsquedas normales (`POST /api/lists/search`) y sólo son visibles a través de `GET /api/lists/trash`.
- **Restauración:** El usuario puede restaurar en cualquier momento una lista de su papelera (`POST /api/lists/:id/restore`), devolviéndola al estado activo (`deletedAt = null`).
- **Purga de 30 días:** Toda lista cuyo tiempo en papelera supere los 30 días naturales ($\text{now} - \text{deletedAt} > 30 \text{ días}$) es purgada y destruida físicamente de la base de datos, eliminando en cascada todos sus ítems subordinados.

## RN-08: Máquina de Estados de Listas
- Los estados válidos son: `BORRADOR`, `CONFIRMADA`, `ELIMINADA`.
- **Transiciones válidas:**
  - `BORRADOR ➔ CONFIRMADA`
  - `BORRADOR ➔ ELIMINADA`
  - `CONFIRMADA ➔ ELIMINADA`
- **Transiciones prohibidas (rechazadas con HTTP 400 Bad Request):**
  - `ELIMINADA ➔ BORRADOR`
  - `ELIMINADA ➔ CONFIRMADA`
  - `CONFIRMADA ➔ BORRADOR`

## RN-09: Idempotencia Operativa
- Si se envía la cabecera `Idempotency-Key` en `POST /api/lists`, peticiones idénticas subsiguientes con la misma clave para el mismo usuario devuelven el registro existente con **HTTP 200 OK** sin duplicar en la base de datos.
