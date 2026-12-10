# Arquitectura de Domus

## 1. Introducción

Este documento describe la arquitectura técnica del proyecto Domus,
sus componentes, responsabilidades, comunicaciones y estructura
interna.

La arquitectura deberá facilitar el mantenimiento, la escalabilidad,
la interoperabilidad y el funcionamiento sobre hardware de recursos
limitados.

## 2. Principios arquitectónicos

- Arquitectura modular.
- Separación de responsabilidades.
- Bajo acoplamiento entre componentes.
- Alta cohesión interna.
- Desarrollo incremental.
- Independencia de fabricantes de dispositivos.
- Seguridad desde el diseño.
- Privacidad desde el diseño.
- Prioridad al funcionamiento local.
- Optimización de recursos.
- Facilidad de mantenimiento.
- Capacidad de ampliación.

## 3. Arquitectura general

Domus estará compuesto por los siguientes componentes:

- Domus Mobile.
- Domus Server.
- Domus Shared.
- Domus Simulator.
- Base de datos SQLite.
- Home Assistant.
- Infraestructura de despliegue.
- Sistema de acceso remoto seguro.

### 3.1. Diagrama general

```mermaid
flowchart TD
    Mobile["Domus Mobile - React Native / Expo"]
    Network["Red local / Tailscale"]
    Server["Domus Server - Node.js / Fastify"]
    Database["SQLite"]
    Simulator["Domus Simulator"]
    HA["Home Assistant"]
    Devices["Dispositivos inteligentes"]

    Mobile <-->|REST / WebSockets| Network
    Network <--> Server
    Server <--> Database
    Server <--> Simulator
    Server <-->|REST / WebSockets| HA
    HA <--> Devices
```

La aplicación móvil no accederá directamente a la base de datos
ni a Home Assistant.

Todas las operaciones de Domus se canalizarán mediante su backend.

## 4. Stack tecnológico

| Componente | Tecnología |
| --- | --- |
| Lenguaje principal | TypeScript |
| Aplicación móvil | React Native |
| Framework móvil | Expo |
| Navegación | Expo Router |
| Estado global | Zustand |
| Backend | Node.js |
| Framework backend | Fastify |
| Base de datos | SQLite |
| Comunicación HTTP | REST API |
| Comunicación en tiempo real | WebSockets |
| Motor domótico | Home Assistant |
| Contenedores | Docker Engine |
| Orquestación local | Docker Compose |
| Acceso remoto | Tailscale |
| Control de versiones | Git |
| Repositorio remoto | GitHub |
| CI/CD | GitHub Actions |
| Gestor de paquetes inicial | npm |
| Monorepositorio | npm Workspaces |
| Calidad de código | ESLint |
| Formateo | Prettier |
| Entorno de desarrollo | WSL 2 / Ubuntu |
| Hardware de producción inicial | Raspberry Pi 3 Model B |

Las versiones concretas de las dependencias se definirán durante
la configuración de cada componente y deberán ser compatibles
con los entornos de desarrollo y producción.

## 5. Estructura del monorepositorio

```text
domus/
├── apps/
│   ├── mobile/
│   └── server/
├── packages/
│   └── shared/
├── infrastructure/
│   ├── docker/
│   ├── home-assistant/
│   └── deployment/
├── scripts/
├── docs/
│   ├── REQUIREMENTS.md
│   ├── ARCHITECTURE.md
│   ├── ROADMAP.md
│   ├── BACKLOG.md
│   ├── INSTALLATION.md
│   ├── HARDWARE.md
│   └── SECURITY.md
├── .github/
│   └── workflows/
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── package.json
├── package-lock.json
└── README.md
```

### 5.1. apps/mobile

Contendrá la aplicación móvil desarrollada mediante React Native
y Expo.

### 5.2. apps/server

Contendrá el backend, la lógica de negocio, la persistencia,
las integraciones y el simulador inicial.

### 5.3. packages/shared

Contendrá los contratos, tipos y esquemas de validación compartidos
entre la aplicación móvil y el servidor.

No contendrá credenciales, lógica exclusiva del servidor ni
dependencias específicas de Node.js o React Native.

### 5.4. infrastructure

Contendrá las configuraciones necesarias para ejecutar y desplegar
los servicios del sistema.

### 5.5. scripts

Contendrá scripts de instalación, mantenimiento, despliegue,
copias de seguridad y otras tareas auxiliares.

### 5.6. docs

Contendrá la documentación técnica y funcional del proyecto.

## 6. Arquitectura de la aplicación móvil

### 6.1. Responsabilidades

- Presentar la información de la vivienda.
- Gestionar la navegación.
- Gestionar la sesión del usuario.
- Enviar peticiones al servidor.
- Recibir actualizaciones en tiempo real.
- Mostrar estados de carga y errores.
- Gestionar las preferencias locales.
- Almacenar credenciales de forma segura.

### 6.2. Estructura propuesta

```text
apps/mobile/
├── app/
│   ├── (auth)/
│   ├── (tabs)/
│   ├── devices/
│   ├── rooms/
│   ├── automations/
│   ├── scenes/
│   └── _layout.tsx
├── src/
│   ├── components/
│   ├── features/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── home/
│   │   ├── rooms/
│   │   ├── devices/
│   │   ├── energy/
│   │   ├── environment/
│   │   ├── automations/
│   │   ├── scenes/
│   │   ├── notifications/
│   │   └── settings/
│   ├── hooks/
│   ├── services/
│   │   ├── api/
│   │   ├── websocket/
│   │   └── storage/
│   ├── stores/
│   ├── theme/
│   ├── constants/
│   └── utils/
├── assets/
├── tests/
├── app.json
├── package.json
└── tsconfig.json
```

### 6.3. Gestión del estado

Se utilizará Zustand para gestionar el estado global cuando
sea necesario.

Se diferenciarán los siguientes tipos de estado:

- Estado local de componentes.
- Estado de autenticación.
- Estado de conexión.
- Estado de preferencias.
- Estado sincronizado con el servidor.

El servidor será la fuente de verdad de los dispositivos,
automatizaciones, escenas y datos de la vivienda.

La aplicación podrá mantener una copia temporal de estos datos
para mejorar la experiencia de usuario.

### 6.4. Navegación

Se utilizará Expo Router.

La navegación se organizará mediante grupos de rutas y pantallas
asociadas a las distintas funcionalidades.

La navegación principal prevista estará formada por:

- Inicio.
- Estancias.
- Dispositivos.
- Automatizaciones.
- Ajustes.

La distribución definitiva se establecerá durante el diseño
de la interfaz de usuario.

## 7. Arquitectura del backend

### 7.1. Responsabilidades

- Autenticación y autorización.
- Gestión de la vivienda.
- Gestión de estancias.
- Gestión de dispositivos.
- Comunicación con proveedores domóticos.
- Gestión de escenas.
- Gestión de automatizaciones.
- Persistencia de datos.
- Procesamiento de históricos.
- Gestión de eventos.
- Comunicación en tiempo real.
- Administración del servidor.

### 7.2. Modelo arquitectónico

El backend seguirá una arquitectura de monolito modular,
inspirada en la arquitectura hexagonal.

Inicialmente no se utilizarán microservicios para evitar
complejidad operativa y consumo innecesario de recursos.

Cada módulo deberá mantener separadas sus responsabilidades
de dominio, aplicación, infraestructura y presentación.

### 7.3. Estructura propuesta

```text
apps/server/
├── src/
│   ├── app.ts
│   ├── server.ts
│   ├── config/
│   ├── plugins/
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── home/
│   │   ├── rooms/
│   │   ├── devices/
│   │   ├── environment/
│   │   ├── energy/
│   │   ├── automations/
│   │   ├── scenes/
│   │   ├── notifications/
│   │   └── system/
│   ├── integrations/
│   │   ├── home-assistant/
│   │   └── simulator/
│   ├── infrastructure/
│   │   ├── database/
│   │   ├── websocket/
│   │   ├── scheduler/
│   │   ├── logging/
│   │   └── events/
│   └── shared/
├── migrations/
├── tests/
├── package.json
└── tsconfig.json
```

### 7.4. Estructura interna de los módulos

```text
modules/devices/
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── services/
├── application/
│   ├── use-cases/
│   └── dto/
├── infrastructure/
│   └── repositories/
├── presentation/
│   ├── routes/
│   ├── controllers/
│   └── schemas/
└── index.ts
```

Esta estructura se aplicará de forma proporcional a la
complejidad de cada módulo.

No se crearán capas o directorios innecesarios cuando
la funcionalidad no lo requiera.

### 7.5. Capas

#### Dominio

Contendrá las entidades, reglas de negocio y contratos
independientes de las tecnologías externas.

#### Aplicación

Contendrá los casos de uso y coordinará las operaciones
del dominio.

#### Infraestructura

Contendrá las implementaciones de persistencia, comunicaciones
e integraciones externas.

#### Presentación

Contendrá las rutas HTTP, controladores, esquemas de entrada
y salida y mecanismos de comunicación con los clientes.

### 7.6. Dependencias entre capas

```mermaid
flowchart TD
    Presentation["Presentación"]
    Application["Aplicación"]
    Domain["Dominio"]
    Infrastructure["Infraestructura"]

    Presentation --> Application
    Application --> Domain
    Infrastructure --> Application
    Infrastructure --> Domain
```

El dominio no dependerá de Fastify, SQLite, Home Assistant
ni otras tecnologías externas.

## 8. Paquete compartido

```text
packages/shared/
├── src/
│   ├── types/
│   ├── schemas/
│   ├── contracts/
│   ├── constants/
│   ├── enums/
│   └── index.ts
├── package.json
└── tsconfig.json
```

El paquete compartido permitirá mantener contratos consistentes
entre el frontend y el backend.

Podrá contener:

- Tipos de dispositivos.
- Estados de dispositivos.
- Capacidades de dispositivos.
- Contratos de la API.
- Esquemas de validación.
- Tipos de eventos.
- Constantes comunes.
- Códigos de error.

Las entidades internas del dominio no deberán exponerse
automáticamente mediante los contratos de la API.

## 9. Comunicación entre componentes

### 9.1. API REST

La API REST se utilizará para:

- Autenticación.
- Consultas de información.
- Creación de recursos.
- Modificación de recursos.
- Eliminación de recursos.
- Ejecución de acciones.
- Consultas de históricos.

La API estará versionada mediante el prefijo:

/api/v1

Endpoints iniciales previstos:

| Método | Endpoint | Finalidad |
| --- | --- | --- |
| GET | /health | Comprobar disponibilidad |
| POST | /api/v1/auth/login | Iniciar sesión |
| POST | /api/v1/auth/logout | Cerrar sesión |
| POST | /api/v1/auth/refresh | Renovar sesión |
| GET | /api/v1/home | Consultar vivienda |
| GET | /api/v1/rooms | Consultar estancias |
| POST | /api/v1/rooms | Crear estancia |
| GET | /api/v1/devices | Consultar dispositivos |
| GET | /api/v1/devices/:id | Consultar dispositivo |
| POST | /api/v1/devices/:id/actions | Ejecutar acción |
| GET | /api/v1/automations | Consultar automatizaciones |
| GET | /api/v1/scenes | Consultar escenas |
| GET | /api/v1/energy | Consultar consumo |
| GET | /api/v1/system/status | Consultar estado del servidor |

Los contratos definitivos se documentarán mediante OpenAPI.

### 9.2. WebSockets

Se utilizarán WebSockets para comunicar eventos en tiempo real.

Endpoint previsto:

/api/v1/ws

Eventos iniciales:

- device.state.changed
- device.availability.changed
- device.added
- device.removed
- sensor.measurement.received
- automation.executed
- scene.executed
- notification.created
- system.status.changed

Ejemplo de evento:

```json
{
  "type": "device.state.changed",
  "timestamp": "2026-01-01T12:00:00Z",
  "data": {
    "deviceId": "device-001",
    "state": {
      "power": true
    }
  }
}
```

La conexión deberá estar autenticada.

Tras una desconexión, la aplicación deberá recuperar el estado
actual del servidor antes de continuar procesando eventos.

## 10. Modelo de dispositivos

Los dispositivos se representarán mediante un modelo común
independiente de su fabricante o protocolo de comunicación.

Cada dispositivo podrá disponer de:

- Identificador interno.
- Identificador externo.
- Nombre.
- Tipo.
- Fabricante.
- Modelo.
- Proveedor.
- Estancia.
- Estado.
- Disponibilidad.
- Capacidades.
- Fecha de última actualización.

Tipos iniciales previstos:

- LIGHT
- SWITCH
- PLUG
- TEMPERATURE_SENSOR
- HUMIDITY_SENSOR
- ENERGY_SENSOR
- CLIMATE
- MOTION_SENSOR
- CONTACT_SENSOR
- UNKNOWN

Las funcionalidades de un dispositivo se determinarán mediante
sus capacidades y no exclusivamente mediante su tipo.

Capacidades iniciales previstas:

- POWER
- BRIGHTNESS
- COLOR
- COLOR_TEMPERATURE
- TEMPERATURE
- HUMIDITY
- ENERGY
- POWER_CONSUMPTION
- BATTERY
- MOTION
- CONTACT

La aplicación móvil deberá adaptar los controles disponibles
a las capacidades reales de cada dispositivo.

## 11. Integraciones domóticas

### 11.1. Abstracción de proveedores

El backend definirá contratos comunes para comunicarse
con diferentes proveedores de dispositivos.

Operaciones previstas:

- Descubrir dispositivos.
- Consultar dispositivos.
- Consultar estados.
- Ejecutar acciones.
- Suscribirse a eventos.
- Comprobar disponibilidad.

Cada proveedor implementará las operaciones que soporte.

### 11.2. Home Assistant

Home Assistant será el proveedor domótico principal.

Domus utilizará sus interfaces REST y WebSocket para:

- Consultar entidades.
- Consultar estados.
- Ejecutar servicios.
- Recibir eventos.
- Detectar cambios de disponibilidad.

Los dispositivos y entidades de Home Assistant se traducirán
al modelo interno de Domus.

Las credenciales de Home Assistant permanecerán exclusivamente
en el servidor.

### 11.3. Protocolos de comunicación

Home Assistant gestionará, cuando sean compatibles, las
integraciones con dispositivos que utilicen:

- WiFi.
- Zigbee.
- Bluetooth.
- Z-Wave.
- MQTT.
- Matter.

La compatibilidad dependerá del hardware disponible,
las integraciones y los dispositivos utilizados.

Algunos protocolos requerirán adaptadores físicos adicionales.

### 11.4. Simulador de dispositivos

Durante las primeras fases de desarrollo se utilizará un
proveedor simulado integrado en el backend.

Permitirá simular:

- Luces.
- Enchufes.
- Sensores de temperatura.
- Sensores de humedad.
- Sensores de consumo energético.
- Cambios de estado.
- Pérdidas de conexión.
- Errores de comunicación.
- Variaciones de mediciones.

El simulador implementará los mismos contratos que los
proveedores reales.

Esto permitirá desarrollar y validar la aplicación sin
necesidad de adquirir dispositivos inteligentes.

## 12. Persistencia de datos

### 12.1. Base de datos

Se utilizará SQLite como base de datos inicial.

La elección responde a:

- Bajo consumo de recursos.
- Facilidad de instalación.
- Ausencia de un servidor de base de datos independiente.
- Facilidad de mantenimiento.
- Portabilidad.
- Adecuación al uso doméstico inicial.

### 12.2. Entidades principales previstas

- User.
- Session.
- Home.
- Room.
- Device.
- DeviceCapability.
- DeviceState.
- DeviceFavorite.
- SensorMeasurement.
- EnergyMeasurement.
- Automation.
- AutomationTrigger.
- AutomationCondition.
- AutomationAction.
- AutomationExecution.
- Scene.
- SceneAction.
- Notification.
- UserPreference.
- SystemEvent.

El modelo definitivo se establecerá durante el diseño
de la base de datos.

### 12.3. Migraciones

Los cambios en la estructura de la base de datos se
gestionarán mediante migraciones versionadas.

No se incluirán bases de datos reales en el repositorio.

### 12.4. Datos históricos

Los datos históricos deberán contar con mecanismos de:

- Retención configurable.
- Agregación de mediciones.
- Eliminación de registros antiguos.
- Optimización de consultas.
- Copias de seguridad.

La frecuencia de almacenamiento y los periodos de retención
se determinarán mediante pruebas de rendimiento y capacidad.

### 12.5. Fuente de verdad

Home Assistant será la fuente de información sobre el estado
observado de los dispositivos que gestione.

Domus será responsable de sus propios datos de aplicación,
usuarios, preferencias, estancias y configuraciones.

Se evitará duplicar información histórica innecesariamente
entre Home Assistant y Domus.

## 13. Automatizaciones y escenas

Las automatizaciones deberán ejecutarse en el servidor,
independientemente del estado de la aplicación móvil.

Una automatización podrá contener:

- Disparadores.
- Condiciones.
- Acciones.
- Estado de activación.
- Historial de ejecuciones.

Inicialmente se implementarán automatizaciones sencillas
basadas en horarios.

Posteriormente se incorporarán condiciones y disparadores
asociados a eventos y sensores.

Domus gestionará inicialmente sus propias automatizaciones
y escenas mediante su backend.

Home Assistant ejecutará las acciones correspondientes
sobre los dispositivos integrados.

Se evitará mantener una misma automatización activa en ambos
sistemas para prevenir ejecuciones duplicadas.

## 14. Seguridad

### 14.1. Autenticación

Se propone utilizar:

- Tokens de acceso de duración limitada.
- Tokens de renovación revocables.
- Hash seguro de contraseñas.
- Almacenamiento seguro de credenciales.
- Control de intentos de autenticación.

La aplicación móvil utilizará almacenamiento seguro
para los tokens de sesión.

### 14.2. Comunicación

Las comunicaciones de producción deberán estar cifradas.

El acceso remoto se realizará inicialmente mediante Tailscale.

No se abrirán puertos directamente a Internet.

Los servicios internos no deberán ser accesibles desde
redes no autorizadas.

### 14.3. Gestión de secretos

Las credenciales y configuraciones sensibles se mantendrán
fuera del repositorio.

Se utilizarán variables de entorno y mecanismos de gestión
de secretos adecuados al entorno de despliegue.

La estrategia detallada se recogerá en SECURITY.md.

## 15. Infraestructura y despliegue

### 15.1. Entorno DEV

El desarrollo se realizará mediante:

- Windows.
- WSL 2.
- Ubuntu.
- Visual Studio Code.
- Docker Engine.
- Docker Compose.
- Expo Go.
- Simulador de dispositivos.

La aplicación móvil podrá ejecutarse en el iPhone durante
el desarrollo.

### 15.2. Entorno PRE

El entorno de validación permitirá comprobar:

- Compilaciones.
- Pruebas de integración.
- Migraciones.
- Actualizaciones.
- Configuraciones de despliegue.
- Compatibilidad con ARM64.

Inicialmente podrá ejecutarse sobre el ordenador de desarrollo,
manteniendo configuraciones y datos independientes de DEV.

### 15.3. Entorno PRO

El hardware inicial previsto será una Raspberry Pi 3 Model B.

La arquitectura objetivo será:

```mermaid
flowchart TD
    Host["Raspberry Pi - Linux ARM64"]
    Docker["Docker Engine / Compose"]
    Server["Contenedor Domus Server"]
    HA["Contenedor Home Assistant"]
    DB["Volumen SQLite"]
    HAData["Volumen Home Assistant"]
    VPN["Tailscale"]

    Host --> Docker
    Host --> VPN
    Docker --> Server
    Docker --> HA
    Server --> DB
    HA --> HAData
    Server <--> HA
    VPN --> Server
```

La viabilidad de ejecutar simultáneamente Domus Server y
Home Assistant sobre la Raspberry Pi inicial deberá validarse.

No se asumirá que el hardware actual es suficiente para
el despliegue definitivo.

### 15.4. Servicios previstos

| Servicio | Puerto interno previsto |
| --- | --- |
| Domus Server | 3000 |
| Home Assistant | 8123 |
| Expo Metro | 8081 |

Los puertos serán configurables.

Los servicios se expondrán únicamente cuando sea necesario
y mediante los mecanismos de acceso autorizados.

SQLite no necesitará un puerto de red independiente.

### 15.5. Persistencia de contenedores

Los datos persistentes deberán almacenarse fuera del sistema
de archivos efímero de los contenedores.

Se utilizarán volúmenes o directorios persistentes para:

- Base de datos SQLite.
- Configuración de Home Assistant.
- Copias de seguridad.
- Otros datos necesarios para la recuperación del sistema.

## 16. Integración y despliegue continuo

Se utilizará GitHub Actions para automatizar progresivamente:

- Instalación de dependencias.
- Comprobación de TypeScript.
- Validación de formato.
- Análisis estático.
- Pruebas automatizadas.
- Compilación.
- Construcción de imágenes Docker.
- Validación de imágenes ARM64.
- Publicación de versiones.
- Despliegues controlados.

Las actualizaciones de producción deberán permitir
la recuperación de una versión anterior.

Los despliegues no serán automáticos hasta que existan
mecanismos adecuados de validación y recuperación.

## 17. Estrategia de pruebas

### Pruebas unitarias

Validarán funciones, entidades y reglas de negocio.

### Pruebas de integración

Validarán la interacción entre módulos, persistencia,
API y proveedores de dispositivos.

### Pruebas de extremo a extremo

Validarán los flujos completos desde la aplicación móvil
hasta el servidor.

### Pruebas de hardware

Validarán el funcionamiento con dispositivos reales y
el rendimiento de la Raspberry Pi.

### Pruebas de recuperación

Validarán la recuperación ante:

- Reinicios.
- Pérdidas de conexión.
- Fallos de servicios.
- Restauración de copias de seguridad.
- Actualizaciones fallidas.

## 18. Observabilidad

El sistema deberá proporcionar mecanismos para consultar:

- Estado de los servicios.
- Errores de aplicación.
- Disponibilidad de dispositivos.
- Uso de memoria.
- Uso de CPU.
- Espacio de almacenamiento.
- Temperatura del servidor.
- Ejecución de automatizaciones.

Se utilizarán registros estructurados y mecanismos de
rotación o limitación de logs.

No se almacenarán credenciales ni tokens en los registros.

## 19. Escalabilidad

La arquitectura deberá permitir incorporar en el futuro:

- Nuevos proveedores domóticos.
- Nuevos tipos de dispositivos.
- Nuevas capacidades.
- Nuevos módulos funcionales.
- Nuevos clientes.
- Bases de datos alternativas.
- Hardware de mayor capacidad.
- Integraciones con asistentes de voz.
- Servicios adicionales.

No se incorporarán tecnologías adicionales hasta que exista
una necesidad funcional o técnica que las justifique.

## 20. Decisiones arquitectónicas

| ID | Decisión |
| --- | --- |
| ADR-001 | Utilizar un monorepositorio |
| ADR-002 | Utilizar TypeScript |
| ADR-003 | Utilizar React Native y Expo |
| ADR-004 | Utilizar Node.js y Fastify |
| ADR-005 | Utilizar un monolito modular |
| ADR-006 | Utilizar SQLite inicialmente |
| ADR-007 | Utilizar Home Assistant como proveedor domótico |
| ADR-008 | Abstraer los proveedores de dispositivos |
| ADR-009 | Utilizar un simulador durante el desarrollo |
| ADR-010 | Utilizar REST y WebSockets |
| ADR-011 | Utilizar Docker Engine sin Docker Desktop |
| ADR-012 | Utilizar Tailscale para el acceso remoto |
| ADR-013 | Priorizar el funcionamiento local |
| ADR-014 | Evitar microservicios inicialmente |
| ADR-015 | Utilizar npm Workspaces |
| ADR-016 | Centralizar el acceso de la aplicación mediante el backend |

Las decisiones podrán revisarse cuando existan motivos
técnicos o funcionales debidamente justificados.

## 21. Validaciones técnicas pendientes

- Compatibilidad de las dependencias con ARM64.
- Rendimiento de Node.js sobre la Raspberry Pi.
- Consumo de memoria de Home Assistant.
- Consumo conjunto de los servicios.
- Capacidad real de almacenamiento.
- Selección de la librería de acceso a SQLite.
- Selección de las herramientas de validación de esquemas.
- Selección de las herramientas de pruebas.
- Estrategia definitiva de autenticación.
- Estrategia de cifrado de las comunicaciones locales.
- Conectividad entre Expo Go y WSL 2.
- Distribución de la aplicación móvil.
- Política de retención de datos.
- Procedimiento de despliegue y recuperación.

La arquitectura descrita constituye el diseño inicial
del proyecto y podrá evolucionar durante su desarrollo.
