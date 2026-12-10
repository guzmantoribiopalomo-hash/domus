# Requisitos del proyecto Domus

## 1. Introducción

Este documento recoge los requisitos funcionales, no funcionales,
técnicos y las restricciones del proyecto Domus.

Su finalidad es establecer el alcance del sistema y servir como
referencia durante su desarrollo, validación y mantenimiento.

## 2. Objetivo del sistema

Domus permitirá gestionar, monitorizar y automatizar los dispositivos
inteligentes de una vivienda mediante una aplicación móvil conectada
a un servidor domótico local.

El sistema deberá priorizar la privacidad, la seguridad, la autonomía,
la interoperabilidad y la facilidad de ampliación.

## 3. Prioridades

| Prioridad | Descripción |
| --- | --- |
| Alta | Imprescindible para la primera versión estable |
| Media | Deseable para la primera versión estable |
| Baja | Opcional o destinada a versiones posteriores |

## 4. Requisitos funcionales

### 4.1. Autenticación y acceso

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-001 | Iniciar sesión mediante credenciales | Alta |
| RF-002 | Cerrar sesión | Alta |
| RF-003 | Mantener la sesión de forma segura | Alta |
| RF-004 | Permitir autenticación biométrica | Media |
| RF-005 | Configurar la conexión con el servidor | Alta |
| RF-006 | Comprobar la disponibilidad del servidor | Alta |
| RF-007 | Permitir acceso desde la red local | Alta |
| RF-008 | Permitir acceso remoto seguro | Alta |

### 4.2. Gestión de la vivienda

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-009 | Configurar los datos de la vivienda | Alta |
| RF-010 | Editar los datos de la vivienda | Alta |
| RF-011 | Crear estancias | Alta |
| RF-012 | Editar estancias | Alta |
| RF-013 | Eliminar estancias | Alta |
| RF-014 | Personalizar el nombre e icono de cada estancia | Media |
| RF-015 | Asignar dispositivos a las estancias | Alta |
| RF-016 | Reordenar las estancias | Media |
| RF-017 | Gestionar varias viviendas | Baja |

### 4.3. Gestión de dispositivos

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-018 | Descubrir dispositivos compatibles | Alta |
| RF-019 | Registrar dispositivos | Alta |
| RF-020 | Eliminar dispositivos registrados | Alta |
| RF-021 | Editar el nombre de los dispositivos | Alta |
| RF-022 | Personalizar el icono de los dispositivos | Media |
| RF-023 | Consultar el estado de los dispositivos | Alta |
| RF-024 | Encender y apagar dispositivos compatibles | Alta |
| RF-025 | Detectar dispositivos no disponibles | Alta |
| RF-026 | Actualizar el estado de los dispositivos en tiempo real | Alta |
| RF-027 | Marcar dispositivos como favoritos | Alta |
| RF-028 | Consultar información técnica de los dispositivos | Media |
| RF-029 | Consultar el nivel de batería de dispositivos compatibles | Media |
| RF-030 | Agrupar dispositivos | Media |

### 4.4. Iluminación

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-031 | Encender y apagar luces | Alta |
| RF-032 | Regular la intensidad de luces compatibles | Alta |
| RF-033 | Modificar el color de luces compatibles | Media |
| RF-034 | Regular la temperatura de color | Media |
| RF-035 | Controlar conjuntamente las luces de una estancia | Media |

### 4.5. Temperatura y humedad

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-036 | Consultar la temperatura actual por estancia | Alta |
| RF-037 | Consultar la humedad actual por estancia | Alta |
| RF-038 | Consultar la temperatura media de la vivienda | Media |
| RF-039 | Consultar la humedad media de la vivienda | Media |
| RF-040 | Almacenar históricos de temperatura | Alta |
| RF-041 | Almacenar históricos de humedad | Alta |
| RF-042 | Mostrar gráficas de temperatura | Alta |
| RF-043 | Mostrar gráficas de humedad | Alta |
| RF-044 | Configurar rangos ambientales personalizados | Media |
| RF-045 | Generar alertas ambientales | Media |
| RF-046 | Consultar la temperatura exterior | Media |
| RF-047 | Controlar sistemas de climatización compatibles | Baja |

### 4.6. Consumo energético

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-048 | Consultar la potencia instantánea de dispositivos compatibles | Alta |
| RF-049 | Consultar el consumo energético acumulado | Alta |
| RF-050 | Consultar el consumo diario | Alta |
| RF-051 | Consultar el consumo semanal | Alta |
| RF-052 | Consultar el consumo mensual | Alta |
| RF-053 | Mostrar gráficas de consumo energético | Alta |
| RF-054 | Configurar el precio de la energía por kWh | Alta |
| RF-055 | Estimar el coste de la energía consumida | Alta |
| RF-056 | Comparar consumos entre dispositivos | Media |
| RF-057 | Generar alertas por consumo excesivo | Media |
| RF-058 | Consultar el consumo eléctrico general de la vivienda | Baja |
| RF-059 | Exportar estadísticas de consumo | Baja |

### 4.7. Automatizaciones

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-060 | Crear automatizaciones | Alta |
| RF-061 | Editar automatizaciones | Alta |
| RF-062 | Eliminar automatizaciones | Alta |
| RF-063 | Activar y desactivar automatizaciones | Alta |
| RF-064 | Programar acciones mediante horarios | Alta |
| RF-065 | Configurar repeticiones por días de la semana | Alta |
| RF-066 | Ejecutar acciones según la temperatura | Media |
| RF-067 | Ejecutar acciones según la humedad | Media |
| RF-068 | Ejecutar acciones según el estado de dispositivos | Media |
| RF-069 | Configurar múltiples condiciones | Media |
| RF-070 | Ejecutar automatizaciones sin conexión de la aplicación móvil | Alta |
| RF-071 | Consultar el historial de ejecuciones | Media |
| RF-072 | Ejecutar automatizaciones mediante geolocalización | Baja |

### 4.8. Escenas

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-073 | Crear escenas | Alta |
| RF-074 | Editar escenas | Alta |
| RF-075 | Eliminar escenas | Alta |
| RF-076 | Ejecutar varias acciones mediante una escena | Alta |
| RF-077 | Personalizar el nombre e icono de las escenas | Media |
| RF-078 | Añadir escenas al panel principal | Media |

### 4.9. Panel principal

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-079 | Mostrar un resumen del estado de la vivienda | Alta |
| RF-080 | Mostrar dispositivos favoritos | Alta |
| RF-081 | Mostrar accesos rápidos a las estancias | Alta |
| RF-082 | Mostrar información ambiental | Alta |
| RF-083 | Mostrar información energética disponible | Alta |
| RF-084 | Mostrar dispositivos no disponibles | Alta |
| RF-085 | Mostrar accesos rápidos a escenas | Media |
| RF-086 | Personalizar el contenido del panel principal | Media |

### 4.10. Notificaciones

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-087 | Generar avisos de dispositivos no disponibles | Media |
| RF-088 | Generar avisos ambientales | Media |
| RF-089 | Generar avisos energéticos | Media |
| RF-090 | Consultar el historial de notificaciones | Media |
| RF-091 | Configurar preferencias de notificaciones | Media |
| RF-092 | Recibir notificaciones push | Media |

### 4.11. Integraciones

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-093 | Integrar Home Assistant | Alta |
| RF-094 | Integrar dispositivos WiFi compatibles | Alta |
| RF-095 | Integrar dispositivos Zigbee compatibles | Alta |
| RF-096 | Sincronizar el estado de los dispositivos integrados | Alta |
| RF-097 | Integrar Amazon Alexa | Media |
| RF-098 | Integrar Google Home | Baja |
| RF-099 | Integrar Apple Home | Baja |
| RF-100 | Incorporar nuevos proveedores mediante módulos | Alta |

### 4.12. Configuración y personalización

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-101 | Configurar las preferencias del usuario | Alta |
| RF-102 | Permitir modo claro y oscuro | Media |
| RF-103 | Configurar las unidades de medida | Media |
| RF-104 | Reordenar dispositivos favoritos | Media |
| RF-105 | Consultar la versión de la aplicación | Alta |
| RF-106 | Consultar la versión del servidor | Alta |
| RF-107 | Configurar el idioma de la aplicación | Baja |

### 4.13. Administración del servidor

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RF-108 | Consultar el estado del servidor | Alta |
| RF-109 | Consultar el espacio de almacenamiento disponible | Media |
| RF-110 | Consultar el uso de memoria y CPU | Media |
| RF-111 | Consultar la temperatura de la Raspberry Pi | Media |
| RF-112 | Generar copias de seguridad | Alta |
| RF-113 | Restaurar copias de seguridad | Alta |
| RF-114 | Consultar registros de errores y eventos | Alta |
| RF-115 | Actualizar el servidor mediante un procedimiento seguro | Alta |

## 5. Requisitos no funcionales

### 5.1. Rendimiento

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RNF-001 | Optimizar el consumo de memoria del servidor | Alta |
| RNF-002 | Optimizar el uso de CPU | Alta |
| RNF-003 | Limitar el crecimiento de los datos históricos | Alta |
| RNF-004 | Mantener una interfaz móvil fluida | Alta |
| RNF-005 | Evitar peticiones innecesarias al servidor | Alta |
| RNF-006 | Utilizar comunicación en tiempo real cuando proceda | Alta |
| RNF-007 | Mostrar confirmación o error de las acciones ejecutadas | Alta |

### 5.2. Seguridad

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RNF-008 | Autenticar las peticiones protegidas | Alta |
| RNF-009 | Almacenar las contraseñas mediante hash seguro | Alta |
| RNF-010 | Proteger las comunicaciones mediante cifrado | Alta |
| RNF-011 | Almacenar las credenciales de forma segura | Alta |
| RNF-012 | Validar los datos recibidos por la API | Alta |
| RNF-013 | Aplicar el principio de mínimo privilegio | Alta |
| RNF-014 | Limitar los intentos de autenticación | Alta |
| RNF-015 | Evitar la exposición directa de servicios a Internet | Alta |
| RNF-016 | Registrar eventos relevantes de seguridad | Alta |
| RNF-017 | Permitir la revocación de sesiones | Alta |

### 5.3. Disponibilidad y fiabilidad

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RNF-018 | Permitir el funcionamiento continuo del servidor | Alta |
| RNF-019 | Recuperar los servicios tras un reinicio | Alta |
| RNF-020 | Mantener los datos tras reiniciar los servicios | Alta |
| RNF-021 | Mantener las automatizaciones sin conexión del teléfono | Alta |
| RNF-022 | Gestionar las pérdidas de conexión | Alta |
| RNF-023 | Mantener las funciones locales sin Internet cuando los dispositivos lo permitan | Alta |
| RNF-024 | Evitar acciones peligrosas tras fallos o reinicios | Alta |
| RNF-025 | Identificar datos desactualizados o no disponibles | Alta |

### 5.4. Usabilidad y accesibilidad

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RNF-026 | Proporcionar una interfaz intuitiva | Alta |
| RNF-027 | Mantener una navegación consistente | Alta |
| RNF-028 | Mostrar mensajes de error comprensibles | Alta |
| RNF-029 | Adaptar la interfaz a diferentes tamaños de pantalla | Alta |
| RNF-030 | Mantener un contraste visual adecuado | Alta |
| RNF-031 | Facilitar el uso mediante tecnologías de asistencia | Media |
| RNF-032 | Utilizar inicialmente el castellano | Alta |

### 5.5. Mantenibilidad y escalabilidad

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RNF-033 | Utilizar una arquitectura modular | Alta |
| RNF-034 | Separar presentación, lógica de negocio y persistencia | Alta |
| RNF-035 | Facilitar la incorporación de nuevos dispositivos | Alta |
| RNF-036 | Facilitar la incorporación de nuevas integraciones | Alta |
| RNF-037 | Mantener la documentación actualizada | Alta |
| RNF-038 | Incorporar pruebas automatizadas | Alta |
| RNF-039 | Gestionar los cambios mediante Git | Alta |
| RNF-040 | Utilizar versionado semántico | Alta |
| RNF-041 | Permitir la actualización independiente de los componentes | Alta |
| RNF-042 | Disponer de procedimientos de recuperación de versiones | Alta |

### 5.6. Privacidad

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RNF-043 | Priorizar el almacenamiento local de los datos | Alta |
| RNF-044 | Minimizar la dependencia de servicios externos | Alta |
| RNF-045 | Evitar el envío innecesario de información a terceros | Alta |
| RNF-046 | Permitir eliminar datos históricos | Media |
| RNF-047 | Configurar la política de retención de datos | Alta |

## 6. Requisitos técnicos

| ID | Requisito | Prioridad |
| --- | --- | --- |
| RT-001 | Utilizar React Native para la aplicación móvil | Alta |
| RT-002 | Utilizar Expo como framework móvil | Alta |
| RT-003 | Utilizar TypeScript | Alta |
| RT-004 | Utilizar Expo Router para la navegación | Alta |
| RT-005 | Utilizar Zustand para el estado global cuando proceda | Alta |
| RT-006 | Utilizar Node.js para el backend | Alta |
| RT-007 | Utilizar Fastify como framework del servidor | Alta |
| RT-008 | Utilizar SQLite como base de datos inicial | Alta |
| RT-009 | Implementar una API REST | Alta |
| RT-010 | Implementar comunicación mediante WebSockets | Alta |
| RT-011 | Integrar Home Assistant como motor domótico | Alta |
| RT-012 | Utilizar Docker Engine | Alta |
| RT-013 | Utilizar Docker Compose | Alta |
| RT-014 | Utilizar Git y GitHub | Alta |
| RT-015 | Utilizar una estructura de monorepositorio | Alta |
| RT-016 | Utilizar GitHub Actions para CI/CD | Media |
| RT-017 | Utilizar Tailscale para el acceso remoto inicial | Alta |
| RT-018 | Permitir el despliegue mediante SSH | Alta |
| RT-019 | Mantener configuraciones independientes por entorno | Alta |
| RT-020 | Permitir actualizaciones OTA compatibles mediante Expo | Media |
| RT-021 | Incorporar un simulador de dispositivos | Alta |
| RT-022 | Validar la compatibilidad con arquitectura ARM64 | Alta |
| RT-023 | Gestionar los cambios de base de datos mediante migraciones | Alta |
| RT-024 | Utilizar versiones compatibles y soportadas de las dependencias | Alta |

## 7. Restricciones del proyecto

| ID | Restricción |
| --- | --- |
| RC-001 | El hardware inicial será una Raspberry Pi 3 Model B |
| RC-002 | La Raspberry dispone de 1 GB de memoria RAM |
| RC-003 | El almacenamiento inicial disponible es de 8 GB |
| RC-004 | El presupuesto inicial de desarrollo será de 0 euros |
| RC-005 | El entorno de desarrollo será Windows con WSL 2 y Ubuntu |
| RC-006 | No se utilizará Docker Desktop |
| RC-007 | Las primeras pruebas móviles se realizarán mediante Expo Go |
| RC-008 | Los primeros dispositivos serán simulados |
| RC-009 | El repositorio de código será privado |
| RC-010 | La compatibilidad dependerá de las capacidades de cada dispositivo |
| RC-011 | No se garantizará el funcionamiento local de dispositivos dependientes de servicios en la nube |
| RC-012 | El control domótico no sustituirá las protecciones físicas de los electrodomésticos |

## 8. Alcance de la primera versión

La versión 1.0.0 deberá permitir:

- Configurar una vivienda.
- Gestionar estancias.
- Gestionar dispositivos compatibles.
- Controlar luces y enchufes.
- Monitorizar temperatura y humedad.
- Consultar el consumo energético disponible.
- Almacenar y visualizar datos históricos.
- Crear escenas y automatizaciones básicas.
- Acceder al sistema de forma local y remota segura.
- Consultar el estado del servidor.
- Realizar y restaurar copias de seguridad.
- Actualizar los componentes del sistema.

Los requisitos de prioridad alta constituirán el alcance objetivo
de la primera versión estable.

Los requisitos de prioridad media se incorporarán según su
viabilidad técnica y el progreso del desarrollo.

Los requisitos de prioridad baja se reservarán principalmente
para versiones posteriores.

## 9. Funcionalidades futuras

- Plano interactivo de la vivienda.
- Control avanzado de climatización.
- Cámaras de seguridad.
- Sensores de puertas y ventanas.
- Detección de presencia.
- Geolocalización.
- Riego automático.
- Gestión de mascotas.
- Monitorización del consumo de agua.
- Gestión de múltiples viviendas.
- Paneles táctiles de pared.
- Widgets para dispositivos móviles.
- Aplicación para Apple Watch.
- Integraciones avanzadas con asistentes de voz.
- Asistente de inteligencia artificial.

## 10. Criterios de aceptación de la versión 1.0.0

La primera versión estable podrá publicarse cuando:

- Los requisitos de prioridad alta estén implementados y validados.
- La aplicación móvil pueda comunicarse con el servidor.
- El sistema permita controlar dispositivos reales compatibles.
- Los sensores proporcionen datos correctamente.
- Las automatizaciones funcionen sin depender del teléfono.
- Los datos persistan tras reiniciar los servicios.
- El acceso local y remoto sea seguro.
- Las copias de seguridad puedan restaurarse correctamente.
- El rendimiento sea adecuado para el hardware de producción.
- No existan errores críticos conocidos.
- La documentación esté actualizada.
- Se hayan realizado pruebas de integración.

## 11. Gestión de requisitos

Los identificadores de requisitos serán únicos y permanentes.

Los requisitos eliminados o sustituidos no reutilizarán sus
identificadores.

Cada requisito podrá estar asociado a una o varias tareas
del backlog mediante sus identificadores DOMUS-XXXX.

Cualquier modificación del alcance deberá reflejarse en este
documento y en la planificación del proyecto.

## 12. Validaciones pendientes

- Rendimiento real de la Raspberry Pi 3 Model B.
- Capacidad de almacenamiento necesaria para producción.
- Compatibilidad de las versiones de las dependencias.
- Compatibilidad de los dispositivos inteligentes disponibles.
- Viabilidad de las integraciones con asistentes de voz.
- Distribución de la aplicación móvil fuera de Expo Go.
- Costes asociados a servicios externos.
- Definición de métricas cuantitativas de rendimiento.
- Política definitiva de almacenamiento de históricos.

Este documento establece los requisitos previstos del sistema.
Su implementación estará condicionada por las validaciones técnicas
realizadas durante el desarrollo.
