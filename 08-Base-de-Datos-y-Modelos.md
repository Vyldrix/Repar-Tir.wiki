# 08. Base de Datos y Modelo de Datos

## Metadatos de la Documentación
- **Qué información contiene:** Modelo Entidad-Relación, esquema Prisma actualizado con cuentas Google (`googleId`), unidades de medida (`unit`) y cantidades fraccionarias (`quantity: Float`).
- **Qué información ya tenemos:** Archivo `prisma/schema.prisma` y sincronización validada con la base de datos `prisma/dev.db`.
- **Qué información falta:** Migración a PostgreSQL [Fase futura].
- **Qué documentar más adelante:** Particionamiento o índices avanzados de alta concurrencia.

---

## 1. Esquema Relacional de Base de Datos

```mermaid
erDiagram
    users ||--o{ lists : "posee (1:N)"
    lists ||--o{ list_items : "contiene (1:N)"
    
    users {
        String id PK "UUID v4 (@default(uuid()))"
        String username UK "Nombre de usuario (@unique)"
        String email UK "Correo electrónico (@unique)"
        String passwordHash "Hash Bcrypt ($2b$10$...) o vacío si es Google"
        String googleId UK "ID único de cuenta Google (@unique, opcional)"
        DateTime createdAt "Timestamp (@default(now()))"
    }

    lists {
        String id PK "UUID v4 (@default(uuid()))"
        String title "Título de lista (máx. 255 chars)"
        String status "Estado (BORRADOR, CONFIRMADA, ELIMINADA)"
        String idempotencyKey "Clave única para evitar duplicados"
        Int participantsCount "Cantidad de personas a repartir (default 1)"
        DateTime deletedAt "Fecha de soft delete en papelera"
        String userId FK "users.id (ON DELETE CASCADE)"
        DateTime createdAt "Timestamp (@default(now()))"
        DateTime updatedAt "Timestamp (@updatedAt)"
    }

    list_items {
        String id PK "UUID v4 (@default(uuid()))"
        String name "Nombre del ítem (máx. 255 chars)"
        Float price "Precio unitario (>= 0)"
        Float quantity "Cantidad decimal continua (Float, default 1)"
        String unit "Unidad de medida (u., kg, g, L, ml, pack, doc.)"
        String listId FK "lists.id (ON DELETE CASCADE)"
        DateTime createdAt "Timestamp (@default(now()))"
        DateTime updatedAt "Timestamp (@updatedAt)"
    }
```

## 2. Definición del Modelo de Datos (Prisma)

- **Tabla `users`:**
  - `id`: String UUID (PK).
  - `username`: String único (nombre de usuario tradicional o nombre de perfil Google sanitizado).
  - `email`: String único con formato de correo electrónico validado.
  - `passwordHash`: String con hash seguro Bcrypt (`$2b$10$...`) con valor por defecto vacío (`""`) para usuarios federados con Google.
  - `googleId`: String opcional y único (`@unique`) que almacena el `sub` de Google Identity Services.
  - `createdAt`: DateTime automático (`@default(now())`).
  - Relación: `lists List[]`.

- **Tabla `lists`:**
  - `id`: String UUID (PK).
  - `title`: String con longitud máxima de 255 caracteres.
  - `status`: String con valor por defecto `'BORRADOR'` (`BORRADOR`, `CONFIRMADA`, `ELIMINADA`).
  - `idempotencyKey`: String opcional para garantizar idempotencia operativa (`@@unique([userId, idempotencyKey])`).
  - `participantsCount`: Entero mayor o igual a 1 (por defecto `1`).
  - `deletedAt`: DateTime opcional para **soft delete** (si es `null`, la lista está activa; si tiene fecha, está en la papelera).
  - `userId`: String FK referenciando a `users(id)` con **`onDelete: Cascade`**.
  - `createdAt` / `updatedAt`: Marcas temporales automáticas.
  - Relación: `items ListItem[]`.
  - **Índices:**
    - `@@index([userId])` para consultas rápidas de listas por usuario.
    - `@@index([deletedAt])` para filtrado de papelera y tareas de purga periódicas.

- **Tabla `list_items` (HU32, HU40):**
  - `id`: String UUID (PK).
  - `name`: String descriptivo del ítem.
  - `price`: Float (número decimal mayor o igual a 0).
  - `quantity`: **Float continuo** mayor a 0 (por defecto `1.0`, permitiendo valores fraccionarios como `1.5`, `0.25`, etc.).
  - `unit`: String indicando la unidad de medida (`u.`, `kg`, `g`, `L`, `ml`, `pack`, `doc.`, por defecto `"u."`).
  - `listId`: String FK referenciando a `lists(id)` con **`onDelete: Cascade`** (al eliminarse o purgarse la lista, sus ítems se eliminan automáticamente).
  - `createdAt` / `updatedAt`: Marcas temporales automáticas.
  - **Índice:** `@@index([listId])` para optimizar consultas de ítems por lista.
