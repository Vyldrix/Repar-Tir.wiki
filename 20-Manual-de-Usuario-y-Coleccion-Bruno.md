# 20. Manual de Usuario y Colección Bruno

## Metadatos de la Documentación
- **Qué información contiene:** Instrucciones para ejecutar la solución en local y mediante Docker, guía de uso de la interfaz web en `/app`, autenticación con Google y consumo de la colección completa en Bruno.
- **Qué información ya tenemos:** Estructura completa de la carpeta `bruno/`, scripts de `package.json`, microservicio gRPC y frontend interactivo con toasts.
- **Qué información falta:** Manual para aplicaciones móviles cliente [Fase futura].
- **Qué documentar más adelante:** Exportación y ejecución automatizada con Bruno CLI en pipelines de CI.

---

## 1. Guía Rápida de Instalación y Ejecución

### 1.1. Ejecución Tradicional con Node.js
```bash
# 1. Clonar el repositorio
git clone https://github.com/Vyldrix/Repar-Tir.git
cd Repar-Tir

# 2. Instalar dependencias
npm install

# 3. Configurar variables de entorno
cp .env.example .env

# 4. Generar cliente Prisma y sincronizar esquema SQLite
npm run prisma:generate
npx prisma db push

# 5. Iniciar en modo desarrollo (levanta API Express y microservicio gRPC)
npm run dev
```
- **Backend API Gateway:** `http://localhost:3000`
- **Microservicio gRPC de Autenticación:** `127.0.0.1:50051`
- **Interfaz Web Frontend:** `http://localhost:3000/app`

---

### 1.2. Ejecución con Docker y Docker Compose (HU29)
Para ejecutar la solución completa en un contenedor aislado con persistencia SQLite:
```bash
# Construir y levantar
docker compose up --build

# En segundo plano (detached)
docker compose up -d --build

# Verificar salud
curl http://localhost:3000/api/health
```

---

## 2. Uso de la Interfaz Web Frontend (`/app`)
1. **Acceso al Panel:** Abrir en el navegador: `http://localhost:3000/app`.
2. **Autenticación Híbrida:**
   - **Tradicional:** Completar email/usuario y contraseña en la tarjeta de login o registro (las pestañas cambian de estilo activándose individualmente).
   - **Google OAuth 2.0:** Presionar el botón oficial de Google Identity Services (*"Continuar como..."* / *Google Sign-In*) para iniciar sesión o registrarse instantáneamente sin contraseña.
3. **Crear Lista:** Ingresar el título y la **Cantidad de Personas a Repartir** (ej. 4). El sistema actualiza la lista reactivamente sin recargas manuales.
4. **Cargar Ítems con Cantidades Fraccionarias y Unidades:**
   - En la tarjeta de la lista, ingresar nombre del ítem, precio ($), cantidad (soporta decimales como `1.5` o `250`) y seleccionar la unidad (`u.`, `kg`, `g`, `L`, `ml`, `pack`, `doc.`).
   - Presionar `➕ Agregar`. Para gramos (`g`) y mililitros (`ml`), el subtotal se computa proporcionalmente respecto al precio por kg o litro.
5. **Confirmar y Repartir Gastos:**
   - Mientras la lista esté en `BORRADOR`, el **Gasto por Persona** se mostrará como `Pendiente (Confirmar para repartir)`.
   - Al presionar **"➔ Confirmar y Repartir"**, la lista pasa a `CONFIRMADA`, se computa el gasto equitativo por participante y se emite la notificación SSE en tiempo real mediante el Worker Thread.
6. **Mover a Papelera:** Presionar el botón unificado `🗑️ Eliminar Lista`. La lista se traslada de inmediato a la papelera (soft delete).
7. **Gestión de Papelera:**
   - Cambiar a la pestaña `🗑️ Papelera de Reciclaje`.
   - Se informa la política de retención automática de 30 días con la cuenta regresiva de días restantes.
   - **Restaurar:** Presionar `♻️ Restaurar Lista` para devolverla al estado activo `BORRADOR`.
   - **Vaciado Inmediato:** Presionar `🧹 Vaciar Papelera Ahora` para ejecutar la purga física inmediata sin esperar los 30 días.
   - **Borrado Permanente:** Presionar `❌ Eliminar Definitivo` en una tarjeta individual. Una vez purgada o eliminada definitivamente, la lista no podrá ser restaurada.

---

## 3. Uso de la Colección de Bruno (HU20, HU31, HU37, HU40, HU41)

El proyecto incluye la colección oficial en la carpeta `bruno/`.

### Estructura de Carpetas en Bruno
- **`Health/`**: Request `Verificar Estado` (`GET /api/health`).
- **`Autenticacion/`**:
  - `Registrar Usuario`: `POST /api/auth/register`.
  - `Iniciar Sesion`: `POST /api/auth/login`. Guarda automáticamente el token retornado en la variable `token`.
  - `Google Login (gRPC)`: `POST /api/auth/google` enviando `{ "idToken": "..." }`.
  - `Google Config`: `GET /api/auth/google/config`.
  - `Renovar Token`: `POST /api/refresh`.
  - `Cerrar Sesion`: `POST /api/auth/logout`.
- **`Listas/`**:
  - `Crear Lista`: `POST /api/lists` (asigna la variable `listId`).
  - `Buscar Listas`: `POST /api/lists/search`.
  - `Actualizar Lista`: `PUT /api/lists/{{listId}}`.
  - `Eliminar Lista (Soft Delete)`: `DELETE /api/lists/{{listId}}`.
  - `Eliminar Lista Definitiva`: `DELETE /api/lists/{{listId}}?permanent=true`.
  - `Cambiar Estado Lista`: `PATCH /api/lists/{{listId}}/status`.
  - `Eventos SSE`: `GET /api/lists/{{listId}}/events`.
- **`Items-y-Gastos/` (HU37, HU40):**
  - `1. Crear Lista con Participantes e Items`: Envío inicial con cantidades decimales y unidades.
  - `2. Agregar Item a Lista`: Incorporación dinámica (`POST /api/lists/{{listId}}/items`).
  - `3. Actualizar Item de Lista`: Modificación de precio, cantidad o unidad (`PUT .../items/{{itemId}}`).
  - `4. Eliminar Item de Lista`: Remoción y recálculo (`DELETE .../items/{{itemId}}`).
- **`Papelera/` (HU37, HU40):**
  - `1. Enviar Lista a Papelera (Soft Delete)`: `DELETE /api/lists/{{listId}}`.
  - `2. Consultar Listas en Papelera`: `GET /api/lists/trash` con días restantes.
  - `3. Restaurar Lista de Papelera`: `POST /api/lists/{{listId}}/restore`.
  - `4. Vaciar Papelera Inmediato (0 Dias)`: `DELETE /api/lists/trash/purge?days=0`.
  - `5. Purgar Listas Expiradas (30 Dias)`: `DELETE /api/lists/trash/purge?days=30`.
  - `6. Proteccion IDOR Restaurar Lista Ajena (403)`: Verificación de seguridad.
- **`Evaluacion-Docente/` (HU31):**
  - 8 escenarios de prueba exhaustivos con scripts de validación (`tests { ... }`) y documentación pedagógica (`docs { ... }`).

### Pasos para usar en Bruno
1. Descargar e instalar [Bruno](https://www.usebruno.com/).
2. Abrir Bruno y seleccionar **"Open Collection"**.
3. Seleccionar la carpeta `bruno/` del repositorio.
4. En la esquina superior derecha, seleccionar el entorno **`Local`**.
5. Ejecutar `Iniciar Sesion` o `Registrar Usuario` para capturar el token y ejecutar cualquier endpoint protegido.
