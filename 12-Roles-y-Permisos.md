# 12. Roles y Permisos (RBAC)

## Metadatos de la Documentación
- **Qué información contiene:** Especificación del middleware de roles y modelo de autorización.
- **Qué información ya tenemos:** Código de `requireRole` en `src/middlewares/auth.middleware.ts`.
- **Qué información falta:** Migración de base de datos para almacenar el campo `role` en la tabla `users` [POR DEFINIR].
- **Qué documentar más adelante:** Jerarquías y matriz de permisos por recurso.

---

## 1. Middleware Factoría `requireRole` (HU15)
El sistema incluye la función de orden superior `requireRole(rolesArray)`:
1. Comprueba que la solicitud fue autenticada previamente mediante `requireAuth` (existencia de `req.user`).
2. Extrae el rol o arreglo de roles asignados al usuario desde su token o sesión (`user.role` o `user.roles`).
3. Si el rol coincide con alguno de los roles permitidos en `rolesArray`, permite el flujo llamando a `next()`.
4. Si el usuario no tiene rol asignado o su rol no está autorizado, retorna **HTTP 403 Forbidden**.

## 2. Control de Recursos por Propietario (Anti-IDOR - HU16)
Independientemente de los roles, las listas están protegidas por propiedad directa:
```typescript
if (list.userId !== req.user.id) {
  res.status(403).json({ message: 'No tienes permiso para editar esta lista' });
  return;
}
```