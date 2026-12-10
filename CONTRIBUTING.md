# Guía de desarrollo de Domus

Este documento establece las normas, convenciones y procedimientos
que deberán seguirse durante el desarrollo del proyecto.

## 1. Metodología de desarrollo

El desarrollo de Domus seguirá una metodología incremental,
organizada mediante tareas, funcionalidades y versiones.

Cada tarea deberá tener un objetivo definido y ser validada
antes de integrarse en el proyecto.

## 2. Identificación de tareas

Las tareas que impliquen modificaciones en el repositorio
seguirán una numeración correlativa.

Formato:

DOMUS-XXXX

Ejemplos:

- DOMUS-0001: Documentación inicial.
- DOMUS-0002: Creación del monorepositorio.
- DOMUS-0003: Configuración de la aplicación móvil.
- DOMUS-0004: Configuración del backend.

Las tareas de preparación del entorno, instalación de herramientas
o configuración externa que no generen modificaciones en el
repositorio no consumirán identificadores DOMUS.

## 3. Estrategia de ramas

El proyecto seguirá una estrategia basada en Git Flow.

| Rama | Finalidad |
| --- | --- |
| main | Versiones estables de producción |
| develop | Integración de funcionalidades |
| feature/* | Desarrollo de funcionalidades |
| fix/* | Corrección de errores durante el desarrollo |
| release/* | Preparación de versiones |
| hotfix/* | Correcciones urgentes en producción |

### Nomenclatura de ramas

Las ramas asociadas a tareas seguirán el formato:

tipo/DOMUS-XXXX--descripcion

Ejemplos:

- feature/DOMUS-0001--documentation
- feature/DOMUS-0002--monorepo
- feature/DOMUS-0003--mobile-setup
- feature/DOMUS-0004--backend-setup
- fix/DOMUS-0020--device-status

Las ramas de versión seguirán el formato:

- release/1.0.0
- hotfix/1.0.1

### Conservación de ramas

Todas las ramas de trabajo se conservarán como histórico
del proyecto, incluso después de su integración.

- No se eliminarán las ramas locales ni remotas.
- No se reutilizarán ramas de tareas finalizadas.
- Cada nueva tarea dispondrá de su propia rama.
- Las ramas cerradas permanecerán sin modificaciones.
- No se habilitará la eliminación automática de ramas.
- La integración de una rama no implicará su eliminación.

El histórico permitirá consultar la evolución del proyecto
y los cambios asociados a cada tarea DOMUS.

## 4. Convención de commits

Se utilizará el estándar Conventional Commits.

| Prefijo | Finalidad |
| --- | --- |
| feat | Nueva funcionalidad |
| fix | Corrección de errores |
| docs | Documentación |
| style | Formato del código |
| refactor | Refactorización |
| perf | Mejoras de rendimiento |
| test | Pruebas |
| build | Compilación y dependencias |
| ci | Integración y despliegue continuo |
| chore | Mantenimiento |
| revert | Reversión de cambios |

Formato recomendado:

tipo(ambito): descripcion

Ejemplos:

- docs(project): add initial documentation
- feat(mobile): add home dashboard
- feat(server): add device endpoint
- fix(devices): correct device status
- chore(project): configure monorepo
- test(server): add device service tests

Los mensajes de commit se redactarán en inglés.

## 5. Flujo de trabajo

Para desarrollar una nueva tarea:

1. Actualizar la rama develop.
2. Crear una rama asociada a la tarea.
3. Implementar los cambios.
4. Ejecutar las comprobaciones y pruebas correspondientes.
5. Actualizar la documentación si procede.
6. Crear los commits necesarios.
7. Publicar la rama en GitHub.
8. Crear una Pull Request hacia develop.
9. Revisar y validar los cambios.
10. Integrar la rama.
11. Eliminar la rama de trabajo.
12. Actualizar el backlog.

No se realizarán cambios directamente sobre main.

## 6. Versionado

El proyecto seguirá el estándar Semantic Versioning (SemVer).

Formato:

MAJOR.MINOR.PATCH

- MAJOR: cambios incompatibles con versiones anteriores.
- MINOR: nuevas funcionalidades compatibles.
- PATCH: correcciones compatibles.

Cada versión estable deberá quedar identificada mediante
una etiqueta Git y documentada en CHANGELOG.md.

## 7. Entornos

### DEV

Entorno de desarrollo local.

- Ordenador Windows.
- WSL 2 y Ubuntu.
- Docker Engine.
- Dispositivos simulados.

### PRE

Entorno de validación previo a producción.

- Pruebas de integración.
- Validación de nuevas versiones.
- Dispositivos de prueba controlados.

### PRO

Entorno de producción.

- Raspberry Pi.
- Dispositivos inteligentes reales.
- Datos reales de la vivienda.
- Automatizaciones activas.

Los entornos deberán mantener sus configuraciones y datos separados.

## 8. Convenciones de código

- Utilizar TypeScript.
- Evitar el uso injustificado de any.
- Utilizar nombres descriptivos en inglés.
- Mantener una arquitectura modular.
- Evitar la duplicación de código.
- Separar la lógica de negocio de la presentación.
- Gestionar correctamente los errores.
- Mantener las dependencias actualizadas y validadas.
- Utilizar ESLint y Prettier.
- Incorporar pruebas automatizadas.

## 9. Idioma

- Código fuente: inglés.
- Nombres de archivos y directorios: inglés.
- Ramas: inglés.
- Commits: inglés.
- Documentación: castellano.
- Interfaz de usuario inicial: castellano.

## 10. Seguridad

- No almacenar credenciales en el repositorio.
- No publicar archivos .env con datos sensibles.
- No incluir tokens ni claves privadas en el código.
- Validar los datos recibidos por la API.
- Aplicar el principio de mínimo privilegio.
- Evitar exponer servicios directamente a Internet.
- Mantener separadas las configuraciones de cada entorno.
- Realizar copias de seguridad antes de cambios críticos.

## 11. Criterios de finalización

Una tarea se considerará completada cuando:

- Cumpla los requisitos definidos.
- El código compile correctamente, cuando proceda.
- Supere las pruebas correspondientes.
- No introduzca errores conocidos.
- La documentación esté actualizada.
- Los cambios estén integrados en develop.
- El backlog refleje su estado.

## 12. Documentación

La documentación deberá mantenerse actualizada durante todo
el ciclo de vida del proyecto.

Las decisiones arquitectónicas relevantes deberán quedar
registradas para facilitar el mantenimiento y la evolución
de Domus.
