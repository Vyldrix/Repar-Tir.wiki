# 08. Base de Datos y Modelo de Datos

## Metadatos de la Documentación
- **Qué información contiene:** Modelo Entidad-Relación, esquema Prisma, tipos, claves e índices.
- **Qué información ya tenemos:** Archivo `prisma/schema.prisma` y migraciones aplicadas.
- **Qué información falta:** Motor para entorno de producción [POR DEFINIR].
- **Qué documentar más adelante:** Entidad relacional para los ítems individuales de listas.

---

## 1. Esquema Relacional de Base de Datos

```mermaid
erDiagram
    users ||--o{ lists : "posee (1:N)"
    
    users {
        String id PK "UUID v4 (@default(uuid()))"
        String username UK "Nombre de usuario (@unique)"
        String email UK "Correo electrónico (@unique)"
        String passwordHash "Hash Bcrypt ($2b$10$...)"
        DateTime createdAt "Timestamp (@default(now()))"
    }

    lists {
        String id PK "UUID v4 (@default(uuid()))"
        String title "Título de lista (máx. 255 chars)"
        String userId FK "users.id (ON DELETE CASCADE)"
        DateTime createdAt "Timestamp (@default(now()))"
        DateTime updatedAt "Timestamp (@updatedAt)"
    }
```

## 2. Definición del Modelo de Datos (Prisma)
- **Tabla `users`:**
  - `id`: String UUID (PK).
  - `username`: String único.
  - `email`: String único con formato de correo validado.
  - `passwordHash`: String con hash Bcrypt (`$2b$10$...`).
  - `createdAt`: DateTime automático.
- **Tabla `lists`:**
  - `id`: String UUID (PK).
  - `title`: String con longitud máxima de 255 caracteres.
  - `userId`: String FK referenciando a `users(id)` con **`onDelete: Cascade`**.
  - `createdAt` / `updatedAt`: Marcas temporales automáticas.
  - **Índice secundario:** `@@index([userId])` para optimizar consultas filtradas por usuario.