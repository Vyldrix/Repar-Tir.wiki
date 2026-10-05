# 10. Frontend

## Metadatos de la Documentación
- **Qué información contiene:** Estado de la interfaz gráfica y directivas de consumo de la API.
- **Qué información ya tenemos:** El repositorio contiene exclusivamente la API backend.
- **Qué información falta:** Selección de tecnología (React, Vue, Next.js, Flutter) y diseño visual [POR DEFINIR].
- **Qué documentar más adelante:** Componentes, librerías de UI y cliente HTTP del frontend.

---

## 1. Estado Actual
- ⚪ **Estado:** **[POR DEFINIR]**
- En el repositorio actual no existe implementación de frontend.

## 2. Requerimientos para la Integración del Cliente
El cliente que consuma este backend deberá cumplir con:
1. **Configuración de CORS:** Utilizar uno de los orígenes de la lista blanca (`http://localhost:5173`, `http://localhost:3000`, etc.) o configurar `ALLOWED_ORIGINS` en el backend.
2. **Ciclo de Sesión:**
   - Enviar el `accessToken` en el encabezado `Authorization: Bearer <token>`.
   - Al recibir un error `401 Unauthorized`, intentar invocar a `POST /refresh` enviando el `refreshToken`.
   - Si la renovación falla (401 o 403), redirigir al login.
3. **Manejo de Errores 429:** Interpretar el código 429 y la cabecera `Retry-After` para notificar al usuario el tiempo restante de bloqueo.