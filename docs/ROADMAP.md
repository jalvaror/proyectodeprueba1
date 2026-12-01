# Roadmap del proyecto

Este documento separa el estado verificable de los objetivos futuros. Una tarea solo se marca como completada cuando existe implementación y, cuando corresponda, pruebas que la respalden.

## Estado actual

- [x] Estructura inicial del monorepo.
- [x] API Express con TypeScript.
- [x] Endpoint raíz y módulo de health check.
- [x] Esquema inicial de usuario en Prisma.
- [x] Migración inicial de PostgreSQL.
- [ ] Verificar instalación limpia y compilación desde cero.
- [ ] Completar configuración y validación de variables de entorno.
- [ ] Añadir pruebas unitarias e integración.
- [ ] Añadir lint y formato consistentes.
- [ ] Añadir CI con GitHub Actions.

## Próximas etapas

### 1. Base técnica confiable
- Definir versiones soportadas de Node.js.
- Validar variables de entorno al iniciar.
- Revisar cierre ordenado del servidor y conexiones.
- Definir manejo centralizado de errores.
- Configurar lint, formato y scripts reproducibles.

### 2. API y persistencia
- Definir requisitos funcionales y casos de uso.
- Completar módulos de usuarios.
- Añadir validación de entrada y respuestas consistentes.
- Definir paginación y filtros donde sean necesarios.
- Añadir pruebas de servicios, rutas y persistencia.

### 3. Seguridad
- Diseñar autenticación y autorización antes de implementarlas.
- Aplicar hashing de contraseñas con un algoritmo adecuado.
- Definir expiración, almacenamiento y revocación de tokens.
- Configurar CORS por entorno y limitar solicitudes sensibles.
- Evitar registrar secretos o datos personales.

### 4. Aplicación cliente
- Confirmar alcance y casos de uso de la aplicación móvil.
- Crear la aplicación Expo y navegación.
- Integrar el cliente API y estados de carga/error.
- Añadir pruebas de componentes y flujos principales.

### 5. Entrega y operación
- Añadir Docker si aporta valor al flujo de desarrollo.
- Configurar CI para instalación, lint, pruebas y build.
- Documentar despliegue y configuración.
- Publicar una demo solo cuando sea estable y segura.

## Criterios de finalización

Una funcionalidad se considera lista cuando:
- cumple un caso de uso documentado;
- valida entradas y gestiona errores;
- tiene pruebas apropiadas;
- no expone secretos;
- está documentada y puede ejecutarse siguiendo el README.
