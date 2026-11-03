# 15. Deployment e Infraestructura

## Metadatos de la Documentación
- **Qué información contiene:** Especificación del pipeline de CI en GitHub Actions, contenerización con Docker, orquestación con Docker Compose, microservicio gRPC y despliegue en Render.
- **Qué información ya tenemos:** `.github/workflows/ci.yml`, `Dockerfile`, `docker-compose.yml` y `render.yaml`.
- **Qué información falta:** Configuración de dominios personalizados y certificados SSL dedicados [Fase futura].
- **Qué documentar más adelante:** Despliegue en clúster Kubernetes o AWS ECS.

---

## 1. Pipeline de CI (GitHub Actions)
Configurado en `.github/workflows/ci.yml`, se ejecuta automáticamente ante pushes o pull requests en `main` y `develop`:
- **Matriz de versiones:** Node.js 20.x y 22.x sobre `ubuntu-latest`.
- **Fases del flujo:**
  1. `npm ci`: Instalación limpia y reproducible de dependencias.
  2. `npm run typecheck`: Comprobación estricta de tipos de TypeScript.
  3. `npm run lint`: Análisis de calidad de código con ESLint.
  4. `npm run test:coverage`: Ejecución de las 96 pruebas modulares con reporte de cobertura.
  5. `npm run build`: Generación del cliente de Prisma y compilación a `dist/index.js`.
  6. Publicación del resumen en el Job Summary de GitHub Actions.

---

## 2. Contenerización con Docker y Docker Compose (HU29)

### 🐳 Dockerfile Multi-Stage
El archivo `Dockerfile` optimiza el tamaño y la seguridad de la imagen separando la etapa de construcción de la de ejecución:
- **Stage 1 (Builder):** `node:20-slim`. Instala dependencias completas, genera el cliente de Prisma, copia esquemas proto y compila el código TypeScript con `npm run build`.
- **Stage 2 (Production):** `node:20-slim`. Copia únicamente `dist/`, `package.json`, `prisma/`, `src/proto/`, `frontend/` y dependencias de producción, exponiendo los puertos `3000` (HTTP Express) y `50051` (gRPC AuthService).

### 📦 Docker Compose
El archivo `docker-compose.yml` orquesta la API, el microservicio gRPC y su volumen de persistencia para SQLite:
```yaml
services:
  repar-tir-backend:
    build: .
    ports:
      - "3000:3000"
      - "50051:50051"
    environment:
      - PORT=3000
      - GRPC_PORT=50051
      - NODE_ENV=production
      - DATABASE_URL=file:/app/data/dev.db
      - GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
    volumes:
      - repar_tir_sqlite_data:/app/data
volumes:
  repar_tir_sqlite_data:
```

### Comandos de Ejecución
```bash
# Construir y levantar
docker compose up --build

# Ejecutar en segundo plano
docker compose up -d --build

# Comprobar salud
curl http://localhost:3000/api/health
```

---

## 3. Despliegue en la Nube (Render)
El archivo `render.yaml` define la infraestructura como código para desplegar automáticamente el servicio web en Render sincronizado con la rama principal, gestionando el build con `npm install && npm run build` y el arranque con `npm start`.
