# 04. Reglas de Negocio

## Metadatos de la Documentación
- **Qué información contiene:** Políticas obligatorias y restricciones de dominio verificadas en el sistema.
- **Qué información ya tenemos:** Validaciones codificadas en controladores, middlewares y modelos.
- **Qué información falta:** Reglas de expiración de cuentas o cuotas máximas de listas por usuario [POR DEFINIR].
- **Qué documentar más adelante:** Reglas comerciales adicionales si se monetiza el servicio.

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

## RN-04: Control de Propiedad y Anti-IDOR
- Toda lista pertenece exclusivamente al usuario autenticado que la creó (`userId`).
- Un usuario no puede leer, modificar ni borrar listas de otros usuarios.
- Intentos de alterar recursos ajenos son denegados con **HTTP 403 Forbidden**.
- Si el identificador solicitado no existe, se retorna **HTTP 404 Not Found**.

## RN-05: Validación de Títulos de Listas
- El título es obligatorio y no puede consistir exclusivamente en espacios en blanco.
- Su longitud no puede superar los 255 caracteres. Se aplica saneamiento y depuración de espacios en blanco en los extremos (`trim()`).

## RN-06: Restricciones de Acceso y Rate Limiting en Login
- Si se superan 5 intentos fallidos de login en una ventana de 15 minutos para la misma IP o cuenta, se bloquea el acceso con **HTTP 429 Too Many Requests**.
- Intentos reiterados duplican la ventana de bloqueo de forma preventiva.