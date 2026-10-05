# 18. Problemas Conocidos y Limitaciones

## Metadatos de la Documentación
- **Qué información contiene:** Deuda técnica identificada y cuellos de botella previstos.
- **Qué información ya tenemos:** Análisis del código implementado.
- **Qué información falta:** Métricas de consumo de RAM bajo carga sostenida [POR DEFINIR].
- **Qué documentar más adelante:** Mejoras de escalabilidad implementadas.

---

## 1. Limitaciones Actuales y Deuda Técnica

### 1.1. Almacenes de Estado en Memoria Volátil
- **Componentes Afectados:** `RefreshTokenStore`, `rateLimitMap` y `rateLimitAuditLogs`.
- **Impacto:** Si la aplicación se reinicia, los refresh tokens revocados y los contadores de rate limiting se pierden. En despliegues distribuidos con múltiples réplicas (clustering), cada nodo maneja su propio estado.
- **Solución futura:** Migrar estos almacenes en memoria hacia una instancia distribuida de **Redis**.

### 1.2. Motor SQLite en Producción
- **Impacto:** SQLite es óptimo para desarrollo y suites de pruebas en CI, pero bloquea el archivo de base de datos (`dev.db`) ante escrituras concurrentes.
- **Solución futura:** Reemplazar el proveedor en `prisma/schema.prisma` por **PostgreSQL** para despliegues productivos.

### 1.3. Ausencia de Ítems Internos en Listas
- **Impacto:** La entidad `List` actualmente administra únicamente un título y marcas temporales, sin soporte para ítems individuales subordinados.
- **Solución futura:** Diseñar la tabla `list_items` con campos de descripción, estado (completado/pendiente) y orden.