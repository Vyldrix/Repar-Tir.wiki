# 10. Frontend

## Metadatos de la Documentación
- **Qué información contiene:** Arquitectura, interfaz gráfica, características visuales, integración con Google Identity Services y directivas de consumo de la API de Repar-Tir.
- **Qué información ya tenemos:** Implementación completa en la carpeta `frontend/` servida en `/app` vía Express (HU30, HU36, HU40, HU41).
- **Qué información falta:** Aplicación móvil en React Native o Flutter [Fase futura].
- **Qué documentar más adelante:** PWA (Progressive Web App) y sincronización offline.

---

## 1. Estado Actual
- 🟢 **Estado:** **IMPLEMENTADO, PULIDO Y OPERATIVO (HU30, HU36 y HU40)**
- La interfaz web se encuentra alojada en la carpeta `frontend/` del repositorio y es servida de forma estática y desacoplada mediante la ruta `/app` (y `/`) de Express:
  - `frontend/index.html`: Estructura HTML5 semántica, contenedores de modales oscuros y Google Identity Services.
  - `frontend/styles.css`: Sistema de diseño moderno en modo oscuro (glassmorphism), pestañas con iluminación mutuamente excluyente y notificaciones flotantes (toasts).
  - `frontend/app.js`: Lógica cliente en JavaScript nativo moderno para consumo de API REST y gRPC, Google Sign-In, streaming SSE y reactividad inmediata.

---

## 2. Características de la Interfaz Web

### 🔐 1. Panel de Autenticación Híbrida y Sesión (HU41)
- **Pestañas Mutuamente Excluyentes:** Alternador visual entre **Iniciar Sesión** y **Registrarse**, asegurando que solo la pestaña activa mantenga el estilo resaltado.
- **Inicio de Sesión con Google OAuth 2.0:** Integración nativa del botón oficial de **Google Identity Services** (`#googleGsiButtonContainer`). Obtiene el Client ID dinámicamente desde `/api/auth/google/config`, autentica al usuario y envía el `idToken` al endpoint `/api/auth/google` que procesa la verificación a través del microservicio gRPC.
- **Almacenamiento Seguro:** Persistencia local de `accessToken`, `refreshToken` y perfil del usuario en `localStorage`.
- **Cierre de Sesión:** Botón de logout con revocación en base de datos mediante `POST /api/auth/logout`.

### ➕ 2. Creación de Listas con Reparto de Gastos
- Formulario de alta rápida con título y **Cantidad de Personas a Repartir** (`participantsCount >= 1`).
- Generador automático de claves `Idempotency-Key` para evitar transacciones duplicadas.
- Actualización reactiva instantánea: al crear una lista, la interfaz se refresca automáticamente sin necesidad de botones manuales de recarga.

### 📊 3. Panel de Listas, Unidades Variables y Reparto Condicionado (HU40)
- **Pestañas de Navegación Activa:** Conmutador estricto entre **Listas Activas** y **Papelera de Reciclaje**.
- **Tarjetas Interactivas de Eventos:**
  - Encabezado con estado (`BORRADOR`, `CONFIRMADA`, `ELIMINADA`), identificador y fecha.
  - **Reparto Condicionado:** En estado `BORRADOR`, el indicador de gasto individual muestra `Pendiente (Confirmar para repartir)`. Una vez que el usuario presiona **"➔ Confirmar y Repartir"**, la lista pasa a `CONFIRMADA`, se activa el cálculo exacto del **Gasto por Persona** y se dispara la tarea pesada en el Worker Thread.
- **Carga de Ítems con Cantidades Fraccionarias y Unidades:**
  - Selector de unidades de medida: `u.` (unidades), `kg` (kilos), `g` (gramos), `L` (litros), `ml` (mililitros), `pack` (paquetes), `doc.` (docenas).
  - Campo de cantidad con soporte decimal continuo (`step="any"`, ej. `1.5` kg, `250` g).
  - Cálculo proporcional automático de subtotales (para gramos y mililitros se prorratea respecto al precio por kilo/litro).
- **Acciones sobre Ítems:** Modal oscuro para edición de nombre, precio, cantidad y unidad, y eliminación individual con recálculo financiero en vivo.

### 🗑️ 4. Papelera de Reciclaje, Retención de 30 Días y Vaciado Inmediato (HU40)
- **Eliminación Unificada:** La acción de borrar una lista activa la traslada automáticamente a la papelera (soft delete) sin botones redundantes ni ambigüedades.
- **Transparencia en Retención:** La vista de papelera informa claramente la política de retención automática de 30 días junto con una cuenta regresiva individual en cada tarjeta.
- **Vaciado Inmediato Definitivo:** Botón **"🧹 Vaciar Papelera Ahora"** que ejecuta `DELETE /api/lists/trash/purge?days=0` para que el usuario pueda purgar toda su papelera al instante si lo desea.
- **Borrado Permanente y Restauración:** Botón para restaurar la lista a estado activo `BORRADOR` y botón para destrucción física definitiva individual (`?permanent=true`). Si una lista es purgada o destruida, queda bloqueada de cualquier intento de restauración.

### 🔔 5. Notificaciones Toast y Streaming SSE
- **Notificaciones Toast Flotantes:** Carteles temporales no intrusivos en la esquina superior para confirmar operaciones (creación de listas, guardado de ítems, restauración, vaciado de papelera o errores).
- **Consola HTTP y Eventos en Vivo:** Monitor visual que traza peticiones HTTP y eventos SSE (`list_processed`) emitidos por el Worker Thread tras confirmar una lista.
