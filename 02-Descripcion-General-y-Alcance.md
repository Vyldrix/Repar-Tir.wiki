# 02. Descripción General y Alcance

## Metadatos de la Documentación
- **Qué información contiene:** Propósito y delimitación de alcance funcional y técnico del sistema, junto con los actores involucrados.
- **Qué información ya tenemos:** Sistema completo con 41 HUs integradas (HU01 a HU41), autenticación dual (JWT/Bcrypt y OAuth 2.0 con Google vía microservicio gRPC), gestión de ítems con unidades de medida y cantidades decimales, reparto condicionado a confirmación, papelera de 30 días con vaciado manual inmediato y 96 pruebas automatizadas.
- **Qué información falta:** Migración a PostgreSQL en la nube para arquitecturas multi-región [Fase futura].
- **Qué documentar más adelante:** Integración con billeteras virtuales o pasarelas de pago.

---

## 1. Descripción del Sistema
**Repar-Tir** actúa como la plataforma central para gestionar listas de compras y gastos compartidos en eventos sociales, comidas comunitarias, asados o viajes. Toda la lógica de negocio se procesa de forma desacoplada y se expone mediante contratos REST estrictos sobre HTTP, un microservicio interno gRPC para autenticación federada con Google (puerto 50051) y una interfaz web interactiva con estética glassmorphism servida en `/app`.

## 2. Objetivos Principales
- **Automatización de Cálculos y Soporte Fraccionario:** Eliminar los errores manuales al registrar compras, calculando automáticamente subtotales según la unidad (`u.`, `kg`, `g`, `L`, `ml`, `pack`, `doc.`) y permitiendo cantidades continuas decimales (`1.5`, `0.75`, etc.). El gasto total acumulado y la división exacta por cada participante se recalculan en tiempo real, activándose el gasto por persona tras la confirmación de la lista.
- **Trazabilidad y Resguardo con Papelera:** Evitar pérdidas accidentales de datos mediante un mecanismo de **papelera de reciclaje (soft delete)** con retención automática de 30 días, vaciado manual inmediato definitivo y capacidad de restauración en cualquier momento.
- **Aislamiento y Privacidad:** Proteger la titularidad de los recursos garantizando que ningún usuario pueda leer, modificar ni borrar listas o ítems ajenos (mitigación estricta anti-IDOR).
- **Seguridad Perimetral y Federación:** Proteger el sistema contra ataques de fuerza bruta mediante rate limiting multicapa, blindar entradas contra inyecciones y proveer autenticación federada segura mediante Google Identity Services y microservicios gRPC.

## 3. Delimitación del Alcance

### 🟢 Alcance Actual (Completado - HU01 a HU41)
- **Gestión de Cuentas Dual (HU01-HU03, HU11, HU14, HU25, HU41):** Registro y login clásico con Bcrypt y JWT, refresh tokens rotativos, cierre de sesión con lista negra, y **OAuth 2.0 con Google vía gRPC** con aprovisionamiento y vinculación automática por correo electrónico.
- **Gestión de Listas y Eventos (HU04-HU07, HU22, HU23, HU32):** Creación, edición de título y cantidad de participantes, búsqueda paginada y control de estados (`BORRADOR`, `CONFIRMADA`, `ELIMINADA`).
- **Gestión de Ítems y Gastos Fraccionarios (HU33, HU40):** Alta, edición y eliminación de ítems con precio, cantidad decimal y unidad de medida (`u.`, `kg`, `g`, `L`, `ml`, `pack`, `doc.`), con cálculo proporcional de subtotales para gramos y mililitros.
- **Reparto Equitativo Condicionado (HU33, HU40):** Cálculo de gasto por persona condicionado al estado `CONFIRMADA` de la lista, reflejando el estado pendiente en borrador.
- **Papelera de Reciclaje y Ciclo de Retención (HU34, HU35, HU40):** Envío unificado a papelera (`DELETE /api/lists/:id`), listado de papelera con cuenta regresiva, restauración activa, vaciado manual inmediato (`DELETE /api/lists/trash/purge?days=0`), borrado individual permanente (`DELETE /api/lists/:id?permanent=true`) y purga física definitiva de listas expiradas (+30 días).
- **Idempotencia y Tareas en Segundo Plano (HU24, HU26):** Deduplicación con cabecera `Idempotency-Key` y ejecución de tareas asíncronas en Worker Threads notificadas por Server-Sent Events (SSE).
- **Interfaz Web Frontend en `/app` (HU27, HU36, HU40, HU41):** Panel interactivo con diseño glassmorphism, Google Sign-In, navegación mutuamente excluyente entre pestañas, modales oscuros, notificaciones flotantes (toasts) y actualización reactiva.
- **Contenerización y Calidad (HU10, HU21, HU28, HU31, HU37, HU38, HU39):** Dockerfile multi-stage, Docker Compose, colección oficial de Bruno y 96 pruebas de integración y unitarias automatizadas en Vitest distribuidas en 8 suites modulares.

### 🔵 Alcance Futuro / Planificado
- Migración del motor relacional SQLite a PostgreSQL para clústeres de alta disponibilidad.
- Integración con aplicaciones móviles nativas (React Native / Flutter).
- Integración con pasarelas de pago y billeteras virtuales para liquidación directa de deudas.

## 4. Actores del Sistema
- **Visitante / Usuario Anónimo:** Puede verificar la salud de la API (`GET /api/health`), registrarse (`POST /api/auth/register`), iniciar sesión clásica (`POST /api/auth/login`) o iniciar sesión federada con Google (`POST /api/auth/google`).
- **Usuario Autenticado:** Posee un token JWT válido y administra exclusivamente sus propias listas, participantes, ítems con unidades variables y papelera.
- **Administrador:** Usuario con rol `admin` con permisos para auditoría global y purga de recursos del sistema.
