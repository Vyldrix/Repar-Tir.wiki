# 14. Testing y Control de Calidad (QA)

## Metadatos de la Documentación
- **Qué información contiene:** Descripción de la suite de pruebas automatizadas y validación de la colección Bruno.
- **Qué información ya tenemos:** Archivo `tests/app.test.ts` con más de 780 líneas de código y aserciones completas.
- **Qué información falta:** Pruebas de estrés masivas [POR DEFINIR].
- **Qué documentar más adelante:** Reportes de cobertura integrados en SonarQube o Codecov.

---

## 1. Estrategia de Testing
El proyecto combina pruebas de integración automáticas con **Vitest + Supertest** y pruebas estructuradas de endpoints mediante **Bruno**.

## 2. Cobertura de Pruebas en `tests/app.test.ts`
La suite incluye aserciones agrupadas que verifican:
- **Salud:** Respuesta 200 de `GET /api/health`.
- **Registro y Bcrypt:** Creación exitosa, cifrado Bcrypt, rechazo de contraseñas cortas y control de duplicados (409).
- **Login y Rate Limit:** Validación por email/username, rechazo con 401, y bloqueo con 429 al exceder 5 intentos.
- **Listas y Anti-IDOR:** Aislamiento total de recursos y bloqueo con 403 Forbidden ante intentos de modificación/borrado cruzado entre usuarios.
- **Sanitización:** Rechazo de payloads con inyecciones SQL (`' OR 1=1 --`), inyecciones NoSQL (`$gt`), caracteres nulos (`\0`) y polución de prototipos (`__proto__`).
- **Colección Bruno (HU20):** Pruebas que validan la existencia e integridad de los archivos `.bru`, entornos y documentación de respuestas exitosas y de error.

## 3. Comandos de Ejecución
```bash
# Ejecutar todas las pruebas
npm test

# Ejecutar con reporte de cobertura
npm run test:coverage
```