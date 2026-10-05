# 20. Manual de Usuario y Colección Bruno

## Metadatos de la Documentación
- **Qué información contiene:** Instrucciones para ejecutar la API y consumir la colección de endpoints en Bruno.
- **Qué información ya tenemos:** Estructura completa de la carpeta `bruno/`.
- **Qué información falta:** Pasos de configuración para despliegues cloud administrados [POR DEFINIR].
- **Qué documentar más adelante:** Exportación de colecciones para testing automatizado con Bruno CLI.

---

## 1. Guía Rápida de Instalación y Ejecución

### 1. Instalar dependencias y preparar entorno
```bash
git clone https://github.com/Vyldrix/Repar-Tir.git
cd Repar-Tir
npm install
cp .env.example .env
```

### 2. Migrar la base de datos
```bash
npm run prisma:generate
npm run prisma:migrate
```

### 3. Iniciar el servidor
```bash
npm run dev
```

---

## 2. Uso de la Colección de Bruno (HU20)

El proyecto incluye una colección completa de Bruno en la carpeta `bruno/`.

### Estructura de la Colección
- **`Health/`**: Request `Verificar Estado` (`GET /api/health`).
- **`Autenticacion/`**:
  - `Registrar Usuario`: `POST /api/auth/register`.
  - `Iniciar Sesion`: `POST /api/auth/login`. Guarda automáticamente el token retornado en la variable de entorno `token`.
- **`Listas/`**:
  - `Crear Lista`: `POST /api/lists` (asigna la variable `listId`).
  - `Buscar Listas`: `POST /api/lists/search`.
  - `Actualizar Lista`: `PUT /api/lists/{{listId}}`.
  - `Eliminar Lista`: `DELETE /api/lists/{{listId}}`.

### Pasos para usar en Bruno
1. Descargar e instalar [Bruno](https://www.usebruno.com/).
2. Abrir Bruno y seleccionar **"Open Collection"**.
3. Seleccionar la carpeta `bruno/` del repositorio.
4. En la esquina superior derecha, seleccionar el entorno **`Local`**.
5. Ejecutar `Iniciar Sesion` para obtener el token y comenzar a probar los endpoints protegidos.