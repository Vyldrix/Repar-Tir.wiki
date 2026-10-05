# 15. Deployment e Infraestructura

## Metadatos de la Documentación
- **Qué información contiene:** Especificación del pipeline de CI en GitHub Actions y requerimientos para el despliegue productivo.
- **Qué información ya tenemos:** `.github/workflows/ci.yml`.
- **Qué información falta:** Proveedor cloud de producción (Render, Railway, AWS) [POR DEFINIR].
- **Qué documentar más adelante:** Scripts de Dockerfile y balanceo de carga.

---

## 1. Pipeline de CI (GitHub Actions)
Configurado en `.github/workflows/ci.yml`, se ejecuta automáticamente ante pushes o pull requests en `main` y `develop`:
- **Matriz de versiones:** Node.js 20.x y 22.x sobre `ubuntu-latest`.
- **Fases del flujo:**
  1. `npm ci`: Instalación limpia de dependencias.
  2. `npm run typecheck`: Comprobación de tipos de TypeScript sin emitir código.
  3. `npm run lint`: Análisis estático con ESLint.
  4. `npm run test:coverage`: Ejecución de pruebas con reporte de cobertura.
  5. `npm run build`: Compilación de Prisma y TypeScript (`dist/index.js`).
  6. Publicación del resumen en el Job Summary de GitHub Actions.

## 2. Estado del Despliegue (Deployment)
- ⚪ **Estado:** **[POR DEFINIR]**
- Actualmente no hay servidores de despliegue configurados. Para ejecutar el entorno de producción en un servidor Node.js:
  ```bash
  npm run build
  npm start
  ```