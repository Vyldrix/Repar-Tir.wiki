# 📍 Características principales

Repar-Tir es un backend desarrollado en Node.js con TypeScript y Express, pensado para apoyar la gestión de usuarios, listas y futuras funcionalidades relacionadas con la seguridad y el control de acceso dentro de la aplicación.

## 1. Arquitectura base

El proyecto cuenta con una estructura inicial clara y modular, diseñada para crecer de forma ordenada:

- `src/app.ts`: configuración central de la aplicación Express
- `src/index.ts`: arranque del servidor y carga de variables de entorno
- `tests/app.test.ts`: pruebas de integración para validar el comportamiento principal

## 2. Servidor HTTP con Express

La API está construida sobre Express, lo que permite:

- definir rutas y endpoints
- manejar solicitudes HTTP
- responder con JSON
- escalar fácilmente con nuevas funcionalidades

## 3. Configuración en TypeScript

Se usa TypeScript para mejorar la mantenibilidad del código y reducir errores durante el desarrollo, permitiendo:

- tipado estático
- mejor organización del proyecto
- mayor seguridad al trabajar con estructuras complejas
- soporte para crecimiento del backend

## 4. Middleware de CORS

La aplicación activa CORS para permitir la comunicación entre el backend y otros clientes o servicios frontales, evitando restricciones de acceso en entornos web.

## 5. Parseo de JSON

El servidor habilita el soporte para recibir y procesar datos JSON en las peticiones, lo cual es esencial para operaciones como:

- registro de usuarios
- creación de listas
- envío de información en requests
