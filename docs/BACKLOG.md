# Backlog de Domus

## 1. Introducción

Este documento recoge las tareas de desarrollo del proyecto Domus,
organizadas por fases, prioridades, dependencias y estados.

El backlog se mantendrá actualizado durante todo el ciclo de vida
del proyecto.

La planificación general se encuentra en ROADMAP.md y los requisitos
del sistema se encuentran en REQUIREMENTS.md.

## 2. Identificación de tareas

Las tareas que impliquen modificaciones en el repositorio tendrán
un identificador único y correlativo.

Formato:

DOMUS-XXXX

Ejemplo:

DOMUS-0001 - Documentación inicial.

Las actividades de instalación, configuración externa, preparación
del entorno o validación manual que no generen modificaciones
en el repositorio no consumirán identificadores DOMUS.

Los identificadores asignados no se reutilizarán.

## 3. Estados

| Estado | Descripción |
| --- | --- |
| BACKLOG | Tarea pendiente de planificación |
| TODO | Tarea planificada |
| IN PROGRESS | Tarea en desarrollo |
| REVIEW | Tarea pendiente de revisión |
| BLOCKED | Tarea bloqueada |
| DONE | Tarea completada |
| CANCELLED | Tarea cancelada |

## 4. Prioridades

| Prioridad | Descripción |
| --- | --- |
| P0 | Crítica o bloqueante |
| P1 | Alta |
| P2 | Media |
| P3 | Baja |

## 5. Tipos de tareas

| Tipo | Descripción |
| --- | --- |
| FEATURE | Nueva funcionalidad |
| FIX | Corrección de errores |
| DOCUMENTATION | Documentación |
| REFACTOR | Refactorización |
| INFRASTRUCTURE | Infraestructura |
| SECURITY | Seguridad |
| TEST | Pruebas |
| MAINTENANCE | Mantenimiento |

## 6. Sprint 0 - Preparación y base técnica

Versión objetivo: 0.1.0.

Estado: IN PROGRESS.

### 6.1. Preparación externa al repositorio

| Actividad | Estado |
| --- | --- |
| Inventario de hardware | DONE |
| Comprobación del software | DONE |
| Instalación de WSL 2 | DONE |
| Instalación de Ubuntu | DONE |
| Instalación de Docker Engine | DONE |
| Instalación de Docker Compose | DONE |
| Validación de Docker | DONE |
| Configuración de VS Code con WSL | DONE |
| Creación del repositorio GitHub | DONE |
| Configuración de main y develop | DONE |
| Instalación de Expo Go | DONE |
| Verificación de Node.js en Ubuntu | TODO |
| Verificación de npm en Ubuntu | TODO |
| Primera ejecución en el iPhone | TODO |
| Validación de conectividad móvil | TODO |
| Preparación de la Raspberry Pi | BACKLOG |
| Validación de la microSD | BACKLOG |
| Configuración de red de la Raspberry Pi | BACKLOG |
| Configuración de SSH | BACKLOG |
| Evaluación de recursos de la Raspberry Pi | BACKLOG |

Estas actividades no tendrán identificadores DOMUS.

### 6.2. Tareas del repositorio

| ID | Tarea | Prioridad | Estado |
| --- | --- | --- | --- |
| DOMUS-0001 | Documentación inicial | P0 | IN PROGRESS |
| DOMUS-0002 | Creación del monorepositorio | P0 | TODO |
| DOMUS-0003 | Configuración de React Native y Expo | P0 | TODO |
| DOMUS-0004 | Creación del backend Fastify | P0 | TODO |
| DOMUS-0005 | Configuración de SQLite | P0 | TODO |
| DOMUS-0006 | Creación del simulador de dispositivos | P0 | TODO |
| DOMUS-0007 | Comunicación entre aplicación y servidor | P0 | TODO |

## 7. Detalle de las tareas del Sprint 0

### DOMUS-0001 - Documentación inicial

- Tipo: DOCUMENTATION
- Prioridad: P0
- Estado: IN PROGRESS
- Versión objetivo: 0.1.0
- Rama: feature/DOMUS-0001--documentation
- Dependencias: ninguna

#### Objetivo

Establecer las bases funcionales, técnicas y organizativas
del proyecto.

#### Subtareas

- [x] Crear README.md.
- [x] Crear CHANGELOG.md.
- [x] Crear CONTRIBUTING.md.
- [x] Configurar .gitignore.
- [x] Crear docs/REQUIREMENTS.md.
- [x] Crear docs/ARCHITECTURE.md.
- [x] Crear docs/ROADMAP.md.
- [x] Crear docs/BACKLOG.md.
- [x] Crear docs/INSTALLATION.md.
- [x] Crear docs/HARDWARE.md.
- [x] Crear docs/SECURITY.md.
- [x] Revisar la documentación.
- [ ] Crear commit.
- [ ] Publicar la rama.
- [ ] Crear Pull Request.
- [ ] Integrar en develop.
- [ ] Verificar la conservación de la rama de trabajo.

#### Criterios de aceptación

- La documentación inicial está completa.
- La arquitectura está definida.
- Los requisitos están identificados.
- La planificación está establecida.
- Las convenciones de desarrollo están documentadas.
- Los cambios están integrados en develop.

---

### DOMUS-0002 - Creación del monorepositorio

- Tipo: INFRASTRUCTURE
- Prioridad: P0
- Estado: TODO
- Versión objetivo: 0.1.0
- Rama: feature/DOMUS-0002--monorepo
- Dependencias: DOMUS-0001

#### Objetivo

Establecer la estructura común de desarrollo de Domus.

#### Subtareas

- [ ] Crear package.json raíz.
- [ ] Configurar npm Workspaces.
- [ ] Crear directorio apps.
- [ ] Crear directorio packages.
- [ ] Crear directorio infrastructure.
- [ ] Crear directorio scripts.
- [ ] Crear paquete shared.
- [ ] Configurar TypeScript base.
- [ ] Configurar ESLint.
- [ ] Configurar Prettier.
- [ ] Configurar scripts comunes.
- [ ] Generar package-lock.json.
- [ ] Validar la instalación de dependencias.
- [ ] Actualizar la documentación.

#### Criterios de aceptación

- El monorepositorio está correctamente configurado.
- npm reconoce los workspaces configurados.
- TypeScript dispone de una configuración común.
- Los scripts principales funcionan correctamente.
- Las dependencias se gestionan desde el repositorio.

#### Requisitos relacionados

RT-003, RT-014, RT-015, RNF-033, RNF-039.

---

### DOMUS-0003 - Configuración de React Native y Expo

- Tipo: FEATURE
- Prioridad: P0
- Estado: TODO
- Versión objetivo: 0.1.0
- Rama: feature/DOMUS-0003--mobile-setup
- Dependencias: DOMUS-0002

#### Objetivo

Crear la estructura inicial de la aplicación móvil Domus.

#### Subtareas

- [ ] Crear apps/mobile.
- [ ] Inicializar el proyecto Expo.
- [ ] Configurar TypeScript.
- [ ] Configurar Expo Router.
- [ ] Configurar Zustand.
- [ ] Configurar la estructura de directorios.
- [ ] Eliminar contenido de ejemplo innecesario.
- [ ] Crear pantalla inicial de Domus.
- [ ] Configurar navegación inicial.
- [ ] Configurar scripts de desarrollo.
- [ ] Validar compatibilidad con el monorepositorio.
- [ ] Actualizar la documentación.

#### Validaciones externas

- [ ] Ejecutar la aplicación mediante Expo Go.
- [ ] Comprobar la visualización en el iPhone.
- [ ] Comprobar la recarga durante el desarrollo.

#### Criterios de aceptación

- La aplicación se ejecuta correctamente en el iPhone.
- Expo Router funciona correctamente.
- TypeScript no presenta errores.
- La aplicación forma parte del monorepositorio.
- La pantalla inicial muestra la identidad de Domus.

#### Requisitos relacionados

RT-001, RT-002, RT-003, RT-004, RT-005, RC-007.

---

### DOMUS-0004 - Creación del backend Fastify

- Tipo: FEATURE
- Prioridad: P0
- Estado: TODO
- Versión objetivo: 0.1.0
- Rama: feature/DOMUS-0004--backend-setup
- Dependencias: DOMUS-0002

#### Objetivo

Crear el servidor inicial de Domus.

#### Subtareas

- [ ] Crear apps/server.
- [ ] Configurar Node.js y TypeScript.
- [ ] Instalar Fastify.
- [ ] Crear app.ts.
- [ ] Crear server.ts.
- [ ] Configurar variables de entorno.
- [ ] Crear .env.example.
- [ ] Configurar el puerto del servidor.
- [ ] Crear endpoint GET /health.
- [ ] Configurar registros estructurados.
- [ ] Configurar gestión inicial de errores.
- [ ] Configurar cierre ordenado del servidor.
- [ ] Configurar scripts de desarrollo.
- [ ] Crear pruebas iniciales.
- [ ] Actualizar la documentación.

#### Criterios de aceptación

- El servidor se inicia correctamente.
- El endpoint /health responde correctamente.
- El puerto puede configurarse.
- TypeScript no presenta errores.
- Las pruebas iniciales se ejecutan correctamente.
- No existen credenciales almacenadas en el repositorio.

#### Requisitos relacionados

RT-003, RT-006, RT-007, RT-009, RNF-028, RNF-038.

---

### DOMUS-0005 - Configuración de SQLite

- Tipo: INFRASTRUCTURE
- Prioridad: P0
- Estado: TODO
- Versión objetivo: 0.1.0
- Rama: feature/DOMUS-0005--sqlite-setup
- Dependencias: DOMUS-0004

#### Objetivo

Establecer la capa inicial de persistencia del servidor.

#### Subtareas

- [ ] Evaluar librerías compatibles con SQLite.
- [ ] Validar compatibilidad con ARM64.
- [ ] Seleccionar la librería de persistencia.
- [ ] Configurar la conexión.
- [ ] Configurar la ruta de almacenamiento.
- [ ] Configurar el sistema de migraciones.
- [ ] Crear una migración inicial.
- [ ] Validar operaciones de lectura y escritura.
- [ ] Configurar el cierre de conexiones.
- [ ] Validar la persistencia tras reinicios.
- [ ] Crear pruebas de integración.
- [ ] Actualizar la documentación.

#### Criterios de aceptación

- SQLite se inicializa correctamente.
- Las migraciones pueden ejecutarse.
- Los datos persisten tras reiniciar el servidor.
- Los archivos de base de datos no se publican en Git.
- Las pruebas de persistencia son satisfactorias.

#### Requisitos relacionados

RT-008, RT-022, RT-023, RNF-020, RNF-043.

---

### DOMUS-0006 - Creación del simulador de dispositivos

- Tipo: FEATURE
- Prioridad: P0
- Estado: TODO
- Versión objetivo: 0.1.0
- Rama: feature/DOMUS-0006--device-simulator
- Dependencias: DOMUS-0004, DOMUS-0005

#### Objetivo

Permitir el desarrollo de Domus sin necesidad de disponer
de dispositivos inteligentes reales.

#### Subtareas

- [ ] Definir el modelo inicial de dispositivo.
- [ ] Definir los tipos de dispositivos.
- [ ] Definir las capacidades.
- [ ] Definir los contratos compartidos.
- [ ] Crear la interfaz inicial de proveedores.
- [ ] Implementar el proveedor simulado.
- [ ] Crear una luz simulada.
- [ ] Crear un enchufe simulado.
- [ ] Crear un sensor de temperatura.
- [ ] Crear un sensor de humedad.
- [ ] Crear un sensor de consumo energético.
- [ ] Simular cambios de estado.
- [ ] Simular variaciones de mediciones.
- [ ] Simular dispositivos no disponibles.
- [ ] Crear endpoints iniciales de consulta.
- [ ] Crear endpoints iniciales de control.
- [ ] Crear pruebas automatizadas.
- [ ] Actualizar la documentación.

#### Criterios de aceptación

- El servidor dispone de dispositivos simulados.
- Los dispositivos pueden consultarse mediante la API.
- Las luces y enchufes pueden encenderse y apagarse.
- Los sensores proporcionan valores simulados.
- El simulador permite representar fallos de disponibilidad.
- No se requiere hardware domótico adicional.

#### Requisitos relacionados

RT-021, RC-008, RF-023, RF-024, RF-025, RF-100.

---

### DOMUS-0007 - Comunicación entre aplicación y servidor

- Tipo: FEATURE
- Prioridad: P0
- Estado: TODO
- Versión objetivo: 0.1.0
- Rama: feature/DOMUS-0007--mobile-server-connection
- Dependencias: DOMUS-0003, DOMUS-0006

#### Objetivo

Establecer la primera comunicación funcional entre
la aplicación móvil y el servidor Domus.

#### Subtareas

- [ ] Configurar la dirección del servidor.
- [ ] Crear cliente HTTP.
- [ ] Crear servicio de conexión.
- [ ] Consultar el endpoint /health.
- [ ] Mostrar el estado de conexión.
- [ ] Consultar dispositivos simulados.
- [ ] Mostrar dispositivos en la aplicación.
- [ ] Enviar acciones de encendido y apagado.
- [ ] Configurar WebSockets.
- [ ] Definir contratos iniciales de eventos.
- [ ] Recibir cambios de estado.
- [ ] Gestionar desconexiones.
- [ ] Implementar reconexión básica.
- [ ] Gestionar errores de comunicación.
- [ ] Validar los flujos principales.
- [ ] Actualizar la documentación.

#### Validaciones externas

- [ ] Validar la conectividad entre WSL y el iPhone.
- [ ] Comprobar las peticiones HTTP desde el iPhone.
- [ ] Comprobar la comunicación mediante WebSockets.
- [ ] Controlar un dispositivo simulado desde el iPhone.

#### Criterios de aceptación

- La aplicación puede comunicarse con el backend.
- El estado de conexión se muestra correctamente.
- Los dispositivos simulados aparecen en la aplicación.
- El usuario puede controlar un dispositivo simulado.
- Los cambios de estado se reflejan en tiempo real.
- Las desconexiones se gestionan correctamente.

Las comunicaciones de esta fase estarán limitadas
al entorno de desarrollo y a datos simulados.

No se habilitará el acceso remoto de producción hasta
implementar los mecanismos de seguridad correspondientes.

#### Requisitos relacionados

RF-005, RF-006, RF-023, RF-024, RF-026,
RT-009, RT-010, RNF-022.

## 8. Dependencias del Sprint 0

```mermaid
flowchart TD
    T1["DOMUS-0001 - Documentation"]
    T2["DOMUS-0002 - Monorepo"]
    T3["DOMUS-0003 - Mobile"]
    T4["DOMUS-0004 - Backend"]
    T5["DOMUS-0005 - SQLite"]
    T6["DOMUS-0006 - Simulator"]
    T7["DOMUS-0007 - Connection"]

    T1 --> T2
    T2 --> T3
    T2 --> T4
    T4 --> T5
    T4 --> T6
    T5 --> T6
    T3 --> T7
    T6 --> T7
```

## 9. Backlog futuro

Las siguientes funcionalidades se encuentran pendientes
de planificación detallada.

Los identificadores DOMUS se asignarán cuando las tareas
se incorporen a una fase de desarrollo concreta.

### Fase 1 - Núcleo del sistema

Versión objetivo: 0.2.0.

- [ ] Diseño del modelo de datos.
- [ ] Gestión de usuarios.
- [ ] Autenticación del backend.
- [ ] Autorización de operaciones.
- [ ] Gestión de sesiones.
- [ ] Renovación y revocación de tokens.
- [ ] Pantalla de inicio de sesión.
- [ ] Almacenamiento seguro de credenciales.
- [ ] Configuración de conexión.
- [ ] Gestión de la vivienda.
- [ ] Gestión de preferencias.
- [ ] Gestión centralizada de errores.
- [ ] Documentación OpenAPI.
- [ ] Pruebas del núcleo del sistema.

### Fase 2 - Control domótico

Versión objetivo: 0.3.0.

- [ ] Consolidación del modelo de dispositivos.
- [ ] Consolidación de proveedores domóticos.
- [ ] Gestión de estancias.
- [ ] Registro de dispositivos.
- [ ] Edición de dispositivos.
- [ ] Eliminación de dispositivos.
- [ ] Asignación de dispositivos a estancias.
- [ ] Gestión de favoritos.
- [ ] Control de luces.
- [ ] Regulación de intensidad.
- [ ] Control de enchufes.
- [ ] Sincronización de estados.
- [ ] Gestión de disponibilidad.
- [ ] Panel principal.
- [ ] Pantallas de detalle.

### Fase 3 - Monitorización

Versión objetivo: 0.4.0.

- [ ] Gestión de mediciones ambientales.
- [ ] Gestión de mediciones energéticas.
- [ ] Persistencia de históricos.
- [ ] Consultas de históricos.
- [ ] Gráficas de temperatura.
- [ ] Gráficas de humedad.
- [ ] Gráficas de consumo energético.
- [ ] Consulta de potencia instantánea.
- [ ] Estadísticas diarias.
- [ ] Estadísticas semanales.
- [ ] Estadísticas mensuales.
- [ ] Configuración del precio de la energía.
- [ ] Estimación de costes.
- [ ] Agregación de datos.
- [ ] Política de retención.

### Fase 4 - Automatizaciones y escenas

Versión objetivo: 0.5.0.

- [ ] Motor de automatizaciones.
- [ ] Gestión de automatizaciones.
- [ ] Disparadores horarios.
- [ ] Condiciones ambientales.
- [ ] Condiciones de dispositivos.
- [ ] Gestión de acciones.
- [ ] Gestión de escenas.
- [ ] Ejecución de escenas.
- [ ] Historial de ejecuciones.
- [ ] Prevención de ejecuciones duplicadas.
- [ ] Gestión de notificaciones.
- [ ] Alertas ambientales.
- [ ] Alertas energéticas.
- [ ] Alertas de disponibilidad.

### Fase 5 - Integración con dispositivos reales

Versión objetivo: 0.6.0.

- [ ] Proveedor Home Assistant.
- [ ] Cliente REST de Home Assistant.
- [ ] Cliente WebSocket de Home Assistant.
- [ ] Descubrimiento de dispositivos.
- [ ] Traducción de entidades.
- [ ] Sincronización de estados.
- [ ] Sincronización de disponibilidad.
- [ ] Ejecución de acciones reales.
- [ ] Integración de luces.
- [ ] Integración de enchufes.
- [ ] Integración de sensores ambientales.
- [ ] Integración de sensores energéticos.
- [ ] Compatibilidad con dispositivos WiFi.
- [ ] Compatibilidad con dispositivos Zigbee.
- [ ] Recuperación de conexiones.

### Fase 6 - Infraestructura y despliegue

Versión objetivo: 0.7.0.

- [ ] Dockerfile del servidor.
- [ ] Configuración de Docker Compose.
- [ ] Configuración de Home Assistant.
- [ ] Configuración de volúmenes.
- [ ] Configuración por entornos.
- [ ] Validación de imágenes ARM64.
- [ ] Configuración de acceso remoto.
- [ ] Cifrado de comunicaciones.
- [ ] Scripts de despliegue.
- [ ] Scripts de actualización.
- [ ] Scripts de copias de seguridad.
- [ ] Scripts de restauración.
- [ ] Procedimiento de rollback.
- [ ] Configuración de GitHub Actions.
- [ ] Monitorización del servidor.

### Fase 7 - Experiencia de usuario

Versión objetivo: 0.8.0.

- [ ] Sistema de diseño.
- [ ] Componentes reutilizables.
- [ ] Consolidación del panel principal.
- [ ] Personalización de estancias.
- [ ] Personalización de dispositivos.
- [ ] Personalización de favoritos.
- [ ] Personalización de escenas.
- [ ] Modo claro.
- [ ] Modo oscuro.
- [ ] Estados de carga.
- [ ] Estados vacíos.
- [ ] Gestión visual de errores.
- [ ] Mejoras de navegación.
- [ ] Mejoras de accesibilidad.
- [ ] Optimización de gráficas.
- [ ] Autenticación biométrica, si resulta viable.
- [ ] Notificaciones push, si resultan viables.

### Fase 8 - Validación y estabilización

Versión objetivo: 0.9.0.

- [ ] Ampliación de pruebas unitarias.
- [ ] Ampliación de pruebas de integración.
- [ ] Pruebas de extremo a extremo.
- [ ] Pruebas de recuperación.
- [ ] Pruebas de migraciones.
- [ ] Pruebas de restauración.
- [ ] Optimización de memoria.
- [ ] Optimización de almacenamiento.
- [ ] Optimización de rendimiento.
- [ ] Revisión de seguridad.
- [ ] Revisión de dependencias.
- [ ] Corrección de errores.
- [ ] Actualización de documentación.
- [ ] Configuración de distribución móvil.

### Fase 9 - Primera versión estable

Versión objetivo: 1.0.0.

- [ ] Preparación de la release.
- [ ] Actualización del versionado.
- [ ] Actualización del changelog.
- [ ] Revisión de documentación.
- [ ] Configuración definitiva de producción.
- [ ] Integración de la versión estable.
- [ ] Publicación de la versión.

## 10. Plantilla de tareas

Las nuevas tareas seguirán la siguiente estructura:

### DOMUS-XXXX - Nombre de la tarea

- Tipo:
- Prioridad:
- Estado:
- Versión objetivo:
- Rama:
- Dependencias:

#### Objetivo

Descripción del objetivo de la tarea.

#### Subtareas

- [ ] Subtarea.

#### Criterios de aceptación

- Criterio verificable.

#### Requisitos relacionados

Identificadores de REQUIREMENTS.md.

#### Observaciones

Decisiones, limitaciones o información adicional.

## 11. Definition of Ready

Una tarea estará preparada para comenzar cuando:

- Disponga de un objetivo definido.
- Tenga un identificador asignado.
- Tenga una prioridad establecida.
- Disponga de criterios de aceptación.
- Sus dependencias estén identificadas.
- Sus bloqueos estén resueltos.
- Su alcance sea razonablemente concreto.

## 12. Definition of Done

Una tarea se considerará completada cuando:

- Cumpla sus criterios de aceptación.
- Todas sus subtareas obligatorias estén completadas.
- El código compile correctamente, cuando proceda.
- Las pruebas correspondientes sean satisfactorias.
- No introduzca errores conocidos.
- No incluya información sensible.
- La documentación esté actualizada.
- Los cambios estén integrados en develop.
- El estado del backlog esté actualizado.

## 13. Gestión del backlog

Las tareas podrán dividirse, ampliarse o reorganizarse
durante el desarrollo.

Los identificadores existentes se conservarán.

Las nuevas tareas recibirán el siguiente identificador
correlativo disponible.

Las actividades externas al repositorio se gestionarán
mediante listas de comprobación independientes.

El backlog futuro se detallará antes de comenzar cada fase.

No se asignarán identificadores anticipadamente a tareas
cuyo alcance todavía no esté suficientemente definido.

## 14. Estado actual

- Sprint activo: Sprint 0.
- Fase activa: Preparación y base técnica.
- Versión objetivo: 0.1.0.
- Tarea activa: DOMUS-0001.
- Último identificador reservado: DOMUS-0007.
- Siguiente identificador disponible: DOMUS-0008.
- Rama de integración: develop.
- Rama de producción: main.
