# Proyecto de portafolio | Ingeniería de Software

[English version](README.en.md)

Proyecto personal de ingeniería de software desarrollado por **Álvaro Fábrega, Ingeniero de Software**. El objetivo es construir una solución funcional aplicando buenas prácticas de diseño, desarrollo, bases de datos, pruebas, seguridad y documentación.

> **Estado:** etapa inicial de desarrollo. Este repositorio contiene la estructura del monorepo, una API base y el esquema inicial de datos. Las funcionalidades descritas como futuras no se consideran implementadas hasta que exista código y pruebas que las respalden.

## Objetivos

- Diseñar y construir una aplicación mantenible con una arquitectura modular.
- Desarrollar una API REST con TypeScript y Node.js.
- Modelar y persistir datos en PostgreSQL mediante Prisma.
- Incorporar pruebas automatizadas, validación y manejo consistente de errores.
- Documentar decisiones técnicas y evolución del producto.
- Explorar una aplicación móvil con React Native y Expo en una etapa posterior.

## Stack actual y planificado

| Área | Tecnología | Estado |
|---|---|---|
| Backend | Node.js, Express, TypeScript | Base inicial |
| Persistencia | PostgreSQL, Prisma | Esquema y migración inicial |
| Seguridad HTTP | Helmet, CORS | Configuración básica |
| Aplicación móvil | React Native, Expo, TypeScript | Planificada; aún sin implementación funcional visible |
| Calidad | Pruebas, lint y CI | Pendiente de completar |

## Arquitectura

El repositorio utiliza un **monorepo** con una API organizada como **monolito modular**. Esta decisión mantiene baja la complejidad operativa y permite separar responsabilidades sin introducir microservicios prematuramente.

```text
.
├── apps/
│   ├── api/             # API Node.js + Express
│   └── mobile/          # Aplicación móvil (planificada)
├── packages/
│   └── shared-types/    # Tipos compartidos (por desarrollar)
├── docs/                # Documentación técnica
├── PLAN_PROYECTO.md
└── README.md
```

## Requisitos

- Node.js y npm compatibles con las dependencias del proyecto.
- PostgreSQL para ejecutar las operaciones de persistencia.
- Una variable de entorno `DATABASE_URL` válida para los comandos de Prisma.

## Puesta en marcha

1. Clona el repositorio.
2. Instala las dependencias desde la raíz:

   ```bash
   npm install
   ```

3. Configura las variables de entorno tomando como referencia `.env.example`. No publiques credenciales reales.
4. Desde la raíz, genera el cliente de Prisma:

   ```bash
   npm run db:generate
   ```

5. Para iniciar la API en desarrollo:

   ```bash
   npm run dev:api
   ```

La configuración de base de datos y las migraciones deben completarse según el entorno local antes de utilizar funcionalidades que dependan de PostgreSQL.

## Endpoints iniciales

| Método | Ruta | Propósito |
|---|---|---|
| GET | `/` | Información básica del servicio |
| GET | `/api/health` | Comprobación de estado |

## Calidad y seguridad

La seguridad y la calidad forman parte de los objetivos del proyecto. La configuración actual incluye Helmet y CORS básico; aún deben incorporarse y verificarse controles adicionales, como validación de entradas, límites de solicitudes, autenticación, autorización, pruebas y configuración segura por entorno.

## Roadmap

Consulta [docs/ROADMAP.md](docs/ROADMAP.md) para ver las siguientes etapas y el estado de implementación.

## Documentación

- [Arquitectura](docs/ARCHITECTURE.md)
- [Configuración de PostgreSQL](docs/POSTGRES_SETUP.md)
- [Plan del proyecto](PLAN_PROYECTO.md)
- [English README](README.en.md)

## Autor

**Álvaro Fábrega** — Ingeniero de Software.

Este proyecto forma parte de mi portafolio profesional y evoluciona de forma incremental. Las decisiones y funcionalidades se documentarán a medida que se implementen y validen.
