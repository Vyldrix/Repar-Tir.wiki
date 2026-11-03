# 04. Reglas de Negocio

## Metadatos de la Documentación
- **Qué información contiene:** Políticas obligatorias, fórmulas matemáticas y restricciones de dominio verificadas en el sistema tras las 41 historias de usuario.
- **Qué información ya tenemos:** Validaciones codificadas en controladores, middlewares, microservicio gRPC, servicios y modelos.
- **Qué información falta:** Reglas de pagos desiguales o propinas [Fase futura].
- **Qué documentar más adelante:** Reglas comerciales o monetización si aplica.

---

## RN-01: Identidad y Unicidad de Cuentas
- Cada cuenta de usuario debe tener un nombre de usuario y un correo electrónico únicos en el sistema.
- Intentos de duplicación devuelven código **HTTP 409 Conflict**.

## RN-02: Política Criptográfica de Contraseñas
- Para el registro tradicional, la contraseña debe contener un mínimo de 6 caracteres.
- Al persistirse, se aplica Bcrypt con factor de costo 10 (`BCRYPT_SALT_ROUNDS`).
- Las contraseñas en texto claro jamás se almacenan ni se devuelven en respuestas JSON.

## RN-03: Ciclo de Vida y Renovación de Sesiones
- El **Access Token** tiene una validez predeterminada de 1 hora (3600 segundos).
- El **Refresh Token** tiene una validez configurable de hasta 7 días (`REFRESH_TOKEN_EXPIRES_IN`).
- La renovación mediante `/refresh` requiere un token activo; tokens revocados son rechazados con **HTTP 403 Forbidden**.
- El endpoint `POST /api/auth/logout` invalida de forma inmediata el refresh token provisto.

## RN-04: Control de Propiedad y Mitigación Anti-IDOR
- Toda lista y todo ítem subordinado pertenece exclusivamente al usuario autenticado que lo creó (`userId`).
- Un usuario no puede leer, modificar, agregar ítems, enviar a papelera, purgar ni restaurar listas de otros usuarios.
- Todo intento de alterar recursos ajenos es denegado estrictamente con **HTTP 403 Forbidden**.
- Si el identificador solicitado no existe, se retorna **HTTP 404 Not Found**.

## RN-05: Reglas de Listas, Títulos y Participantes
- El título es obligatorio, no puede estar vacío y tiene una longitud máxima de 255 caracteres (`trim()`).
- La cantidad de participantes (`participantsCount`) debe ser un número entero mayor o igual a 1 (por defecto `1`).

## RN-06: Gestión de Ítems, Unidades Variables y Fórmulas de Cálculo
- Cada ítem registrado en una lista debe poseer un nombre obligatorio no vacío (máximo 255 caracteres).
- El precio unitario (`price`) debe ser un valor numérico mayor o igual a 0.
- La cantidad (`quantity`) admite **valores decimales continuos** (`Float`, mayor a 0, ej. `1.5` kg, `250` g).
- Unidades de medida permitidas: `u.` (unidad), `kg` (kilogramos), `g` (gramos), `L` (litros), `ml` (mililitros), `pack` (paquete), `doc.` (docena). Por defecto se utiliza `u.`.
- **Fórmulas matemáticas del sistema:**
  - Subtotal proporcional para unidades menores (`g` y `ml` expresadas en base a precio por kg / litro):  
    $$\text{subtotal} = \text{price} \times \left(\frac{\text{quantity}}{1000}\right)$$
  - Subtotal estándar para el resto de unidades (`u.`, `kg`, `L`, `pack`, `doc.`):  
    $$\text{subtotal} = \text{price} \times \text{quantity}$$
  - Total consolidado de la lista:  
    $$\text{totalAmount} = \sum_{i=1}^{n} \text{subtotal}_i$$
  - **Reparto equitativo condicionado (Gasto por Persona):**
    - Mientras la lista permanezca en estado `BORRADOR`, el gasto por persona figura en estado **"Pendiente"** ya que la compra y participantes no han sido cerrados ni repartidos.
    - Una vez que la lista pasa al estado `CONFIRMADA` (acción *➔ Confirmar y Repartir*), el sistema computa y expone el gasto individual por persona:  
      $$\text{amountPerPerson} = \frac{\text{totalAmount}}{\text{participantsCount}}$$
  - Todos los importes se redondean con precisión de 2 decimales.

## RN-07: Ciclo de Vida de Papelera, Vaciado Inmediato y Retención
- **Acción unificada de eliminación:** Al eliminar una lista activa (`DELETE /api/lists/:id`), el sistema la envía automáticamente a la papelera asignando `deletedAt = now()` y actualizando su estado a `ELIMINADA` (**Soft Delete**).
- **Aislamiento en búsquedas:** Las listas en papelera quedan excluidas de las consultas regulares y sólo son visibles a través del panel de papelera (`GET /api/lists/trash`).
- **Restauración:** El usuario puede restaurar en cualquier momento una lista de su papelera (`POST /api/lists/:id/restore`), devolviéndola al estado activo `BORRADOR` (`deletedAt = null`).
- **Retención y purga automática (30 días):** Las listas que superen los 30 días naturales en la papelera son eliminadas físicamente de forma permanente junto a sus ítems asociados.
- **Vaciado manual inmediato:** El usuario puede vaciar su papelera en cualquier momento sin esperar los 30 días mediante `DELETE /api/lists/trash/purge?days=0`, realizando un borrado físico irreversible de todas sus listas eliminadas.
- **Borrado permanente selectivo:** Mediante `DELETE /api/lists/:id?permanent=true`, se destruye físicamente una lista específica y sus ítems de forma irreversible.
- **Bloqueo estricto de restauración post-purga:** Una vez eliminada permanentemente una lista, no existe en la base de datos y cualquier intento de restauración retorna **HTTP 404 Not Found**.

## RN-08: Máquina de Estados de Listas
- Los estados válidos son: `BORRADOR`, `CONFIRMADA`, `ELIMINADA`.
- **Transiciones válidas:**
  - `BORRADOR ➔ CONFIRMADA`
  - `BORRADOR ➔ ELIMINADA`
  - `CONFIRMADA ➔ ELIMINADA`
- **Transiciones prohibidas (rechazadas con HTTP 400 Bad Request):**
  - `ELIMINADA ➔ BORRADOR` (a excepción de la acción oficial de restauración `restore`)
  - `ELIMINADA ➔ CONFIRMADA`
  - `CONFIRMADA ➔ BORRADOR`

## RN-09: Idempotencia Operativa
- Si se envía la cabecera `Idempotency-Key` en `POST /api/lists`, peticiones idénticas subsiguientes con la misma clave para el mismo usuario devuelven el registro existente con **HTTP 200 OK** sin duplicar en la base de datos.

## RN-10: Autenticación Federada (Google OAuth 2.0 con gRPC)
- La autenticación federada valida criptográficamente el token ID emitido por Google mediante la librería oficial de Google dentro del microservicio gRPC.
- Si el identificador de Google (`googleId`) ya está asociado a un usuario, se emite inmediatamente el par Access Token / Refresh Token.
- Si el correo electrónico de la cuenta de Google coincide con un usuario previamente registrado con contraseña, se vincula automáticamente su `googleId` permitiendo en adelante ambos métodos de acceso.
- Si el usuario no existe, se genera una nueva cuenta de forma automática, asignando su correo verificado, su nombre de perfil como nombre de usuario (agregando un sufijo aleatorio en caso de colisión) y una contraseña vacía.
