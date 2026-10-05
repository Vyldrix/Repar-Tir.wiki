# 16. Git y Metodología de Trabajo

## Metadatos de la Documentación
- **Qué información contiene:** Flujo de trabajo, convenciones de ramas y trazabilidad de las 20 Historias de Usuario.
- **Qué información ya tenemos:** Historial completo de commits y merges en el repositorio.
- **Qué información falta:** Reglas de aprobación de Pull Requests requeridas en GitHub [POR DEFINIR].
- **Qué documentar más adelante:** Versiones semánticas etiquetadas con git tags (`v1.0.0`).

---

## 1. Metodología de Ramas
El proyecto utiliza GitFlow adaptado por Historias de Usuario (HU):
- `main`: Rama de producción estable.
- `develop`: Rama de integración continua.
- `developerLautaro` / `developerMayra`: Ramas de trabajo de los desarrolladores.
- `HU-#<Número>-<Descripción>`: Ramas de características fusionadas mediante Pull Requests.

## 2. Matriz de Historias de Usuario (HU01 - HU20)

| Historia de Usuario | Descripción | Estado |
| :--- | :--- | :---: |
| **HU01** | Lógica de formulario y registro de usuarios | 🟢 IMPLEMENTADO |
| **HU02** | Lógica de inicio de sesión | 🟢 IMPLEMENTADO |
| **HU03** | Creación de listas | 🟢 IMPLEMENTADO |
| **HU04** | Edición de listas | 🟢 IMPLEMENTADO |
| **HU05** | Eliminación de listas | 🟢 IMPLEMENTADO |
| **HU06** | Consulta y búsqueda de listas con paginación | 🟢 IMPLEMENTADO |
| **HU07** | Seguridad, cifrado y JWT | 🟢 IMPLEMENTADO |
| **HU08** | Tiempos de respuesta y Rate Limiting global | 🟢 IMPLEMENTADO |
| **HU09** | Integración Continua con GitHub Actions | 🟢 IMPLEMENTADO |
| **HU10** | Persistencia relacional con Prisma ORM y SQLite | 🟢 IMPLEMENTADO |
| **HU11** | Cifrado de contraseñas mediante hash con Bcrypt | 🟢 IMPLEMENTADO |
| **HU12** | Validación reforzada de credenciales con JWT en login | 🟢 IMPLEMENTADO |
| **HU13** | Renovación de tokens mediante `/refresh` y Refresh Tokens | 🟢 IMPLEMENTADO |
| **HU14** | Middleware `requireAuth` estricto | 🟢 IMPLEMENTADO |
| **HU15** | Middleware factoría `requireRole` para control de roles | 🟢 IMPLEMENTADO |
| **HU16** | Protección contra vulnerabilidades IDOR | 🟢 IMPLEMENTADO |
| **HU17** | Configuración de orígenes autorizados en CORS | 🟢 IMPLEMENTADO |
| **HU18** | Rate limiting específico y auditoría en login | 🟢 IMPLEMENTADO |
| **HU19** | Sanitización contra inyecciones SQL, NoSQL y XSS | 🟢 IMPLEMENTADO |
| **HU20** | Colección oficial de endpoints en Bruno | 🟢 IMPLEMENTADO |

## 3. Equipo de Desarrollo
- **Lautaro Loyola** ([@Vyldrix](https://github.com/Vyldrix))
- **Mayra Moyano** ([@MayraMoy](https://github.com/MayraMoy))