# 18. Problemas Conocidos y Limitaciones

## Metadatos de la Documentación
- **Qué información contiene:** Deuda técnica identificada, cuellos de botella previstos y estado de resolución de limitaciones anteriores.
- **Qué información ya tenemos:** Análisis del código implementado tras 38 historias de usuario.
- **Qué información falta:** Métricas de consumo de RAM bajo concurrencia masiva sostenida [Fase futura].
- **Qué documentar más adelante:** Adopción de clústeres Redis y bases de datos cloud.

---

## 1. Limitaciones Actuales y Deuda Técnica

### 1.1. Almacenes de Estado en Memoria Volátil
- **Componentes Afectados:** `RefreshTokenStore`, `rateLimitMap` y `rateLimitAuditLogs`.
- **Impacto:** Si la aplicación se reinicia, los refresh tokens revocados y los contadores de rate limiting se reinicializan. En despliegues distribuidos con múltiples réplicas (clustering), cada nodo maneja su propio estado en memoria.
- **Solución futura:** Migrar estos almacenes en memoria hacia una instancia distribuida de **Redis**.

### 1.2. Motor SQLite en Producción
- **Impacto:** SQLite es óptimo para desarrollo, pruebas en CI y entornos contenerizados de prueba, pero bloquea el archivo de base de datos (`dev.db`) ante escrituras altamente concurrentes.
- **Solución futura:** Reemplazar el proveedor en `prisma/schema.prisma` por **PostgreSQL** para despliegues productivos de alta concurrencia.

---

## 2. Limitaciones Anteriores Resueltas

### ✅ 2.1. Gestión de Ítems Internos y Reparto de Gastos
- **Estado anterior:** La entidad `List` administraba únicamente un título y marcas temporales, sin soporte para gastos individuales.
- **Resolución (HU32 y HU33):** Se implementó el modelo relacional `ListItem`, el conteo de personas (`participantsCount`) y el cálculo matemático automático de `totalAmount` y `amountPerPerson`.

### ✅ 2.2. Borrado Accidental e Irrecuperable
- **Estado anterior:** La eliminación ejecutaba un `hard delete` inmediato e irrecuperable en la base de datos.
- **Resolución (HU34 y HU35):** Se incorporó la papelera de reciclaje con `deletedAt` (soft delete), consulta con días restantes, restauración activa (`/restore`) y purga definitiva tras 30 días.

### ✅ 2.3. Interfaz Gráfica para Pruebas
- **Estado anterior:** Inexistencia de interfaz web, requiriendo clientes HTTP externos.
- **Resolución (HU30 y HU36):** Se implementó la interfaz gráfica interactiva en `frontend/` servida en `/app`.
