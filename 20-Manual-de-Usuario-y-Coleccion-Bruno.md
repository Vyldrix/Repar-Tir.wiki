# 20. Manual de Usuario y Colección Bruno

## Metadatos de la Documentación
- **Qué información contiene:** Instrucciones para ejecutar la solución en local y mediante Docker, guía de uso de la interfaz web en `/app` y consumo de la colección completa en Bruno.
- **Qué información ya tenemos:** Estructura completa de la carpeta `bruno/`, scripts de `package.json` y frontend interactivo.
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

# 4. Generar cliente Prisma y ejecutar migraciones SQLite
npm run prisma:generate
npm run prisma:migrate

# 5. Iniciar en modo desarrollo
npm run dev
```
- **Backend API:** `http://localhost:3000`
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
1. Abrir en el navegador: `http://localhost:3000/app`.
2. **Iniciar Sesión o Registrarse:** En la tarjeta izquierda, completar email y contraseña.
3. **Crear Lista:** Ingresar el título y la **Cantidad de Personas a Repartir** (ej. 4).
4. **Cargar Ítems:** En la tarjeta de la lista creada, ingresar nombre de ítem, precio ($) y cantidad, y presionar `➕ Agregar`.
5. **Observar Cálculos:** El cuadro superior muestra en tiempo real el **Total Gastos**, los **Participantes** y el **Gasto por Persona** ($).
6. **Mover a Papelera:** Presionar `🗑️ Enviar a Papelera`.
7. **Restaurar:** Pasar a la pestaña `🗑️ Papelera de Reciclaje`, observar los días restantes de retención (30 días) y hacer clic en `♻️ Restaurar Lista`.

---

## 3. Uso de la Colección de Bruno (HU20, HU31 y HU37)

El proyecto incluye la colección oficial en la carpeta `bruno/`.

### Estructura de Carpetas en Bruno
- **`Health/`**: Request `Verificar Estado` (`GET /api/health`).
- **`Autenticacion/`**:
  - `Registrar Usuario`: `POST /api/auth/register`.
  - `Iniciar Sesion`: `POST /api/auth/login`. Guarda automáticamente el token retornado en la variable `token`.
- **`Listas/`**:
  - `Crear Lista`: `POST /api/lists` (asigna la variable `listId`).
  - `Buscar Listas`: `POST /api/lists/search`.
  - `Actualizar Lista`: `PUT /api/lists/{{listId}}`.
  - `Eliminar Lista`: `DELETE /api/lists/{{listId}}`.
  - `Cambiar Estado Lista`: `PATCH /api/lists/{{listId}}/status`.
- **`Items-y-Gastos/` (HU37):**
  - `1. Crear Lista con Participantes e Items`: Envío inicial con cálculo consolidado.
  - `2. Agregar Item a Lista`: Incorporación dinámica (`POST /api/lists/{{listId}}/items`).
  - `3. Actualizar Item de Lista`: Modificación de precio o cantidad (`PUT .../items/{{itemId}}`).
  - `4. Eliminar Item de Lista`: Remoción y recálculo (`DELETE .../items/{{itemId}}`).
- **`Papelera/` (HU37):**
  - `1. Enviar Lista a Papelera (Soft Delete)`: `DELETE /api/lists/{{listId}}`.
  - `2. Consultar Listas en Papelera`: `GET /api/lists/trash` con días restantes.
  - `3. Restaurar Lista de Papelera`: `POST /api/lists/{{listId}}/restore`.
  - `4. Purgar Listas Expiradas (30 Dias)`: `DELETE /api/lists/trash/purge?days=30`.
  - `5. Proteccion IDOR Restaurar Lista Ajena (403)`: Verificación de seguridad.
- **`Evaluacion-Docente/` (HU31):**
  - 8 escenarios de prueba exhaustivos con scripts de validación (`tests { ... }`) y documentación pedagógica (`docs { ... }`).

### Pasos para usar en Bruno
1. Descargar e instalar [Bruno](https://www.usebruno.com/).
2. Abrir Bruno y seleccionar **"Open Collection"**.
3. Seleccionar la carpeta `bruno/` del repositorio.
4. En la esquina superior derecha, seleccionar el entorno **`Local`**.
5. Ejecutar `Iniciar Sesion` para capturar el token y ejecutar cualquier endpoint protegido.
