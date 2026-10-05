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
## 4. Pruebas de test

- **Todas las pruebas:**
<img width="687" height="793" alt="Captura de pantalla 2026-10-05 161205" src="https://github.com/user-attachments/assets/a7fb9eda-2827-4058-95f8-6dc8beeaf7fe" />

- **Cobertura de las pruebas:**
<img width="823" height="356" alt="Captura de pantalla 2026-10-05 161327" src="https://github.com/user-attachments/assets/aba91391-a273-467b-aa1b-7e947331644b" />
