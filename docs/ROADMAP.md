# Hoja de ruta de Domus

## 1. Introducción

Este documento establece la planificación general del desarrollo
de Domus, organizada mediante fases, versiones e hitos.

La hoja de ruta permitirá conocer el estado del proyecto,
identificar sus objetivos y establecer las prioridades de
desarrollo.

Las tareas individuales se gestionarán en BACKLOG.md.

## 2. Estrategia de desarrollo

El desarrollo seguirá una estrategia incremental.

Cada fase deberá proporcionar una base funcional sobre la
que puedan construirse las siguientes funcionalidades.

Se priorizarán los siguientes aspectos:

- Disponer de una base técnica sólida.
- Validar las funcionalidades progresivamente.
- Evitar inversiones económicas prematuras.
- Desarrollar inicialmente mediante dispositivos simulados.
- Reducir las dependencias externas.
- Validar el hardware antes del despliegue definitivo.
- Mantener la seguridad durante todo el desarrollo.
- Evitar funcionalidades innecesarias antes de completar
  el núcleo del sistema.

Las fases no tendrán inicialmente fechas de finalización
obligatorias.

El avance dependerá de la disponibilidad, la complejidad
de las tareas y las validaciones técnicas realizadas.

## 3. Resumen de versiones

| Fase | Versión objetivo | Descripción | Estado |
| --- | --- | --- | --- |
| 0 | 0.1.0 | Preparación y base técnica | En curso |
| 1 | 0.2.0 | Núcleo del sistema | Pendiente |
| 2 | 0.3.0 | Control domótico | Pendiente |
| 3 | 0.4.0 | Monitorización | Pendiente |
| 4 | 0.5.0 | Automatizaciones y escenas | Pendiente |
| 5 | 0.6.0 | Integración con dispositivos reales | Pendiente |
| 6 | 0.7.0 | Infraestructura y despliegue | Pendiente |
| 7 | 0.8.0 | Experiencia de usuario | Pendiente |
| 8 | 0.9.0 | Validación y estabilización | Pendiente |
| 9 | 1.0.0 | Primera versión estable | Pendiente |

Las versiones indicadas representan objetivos iniciales
y podrán modificarse durante el desarrollo.

## 4. Fase 0 - Preparación y base técnica

### Versión objetivo

0.1.0

### Objetivo

Preparar el entorno de desarrollo y establecer una base
técnica funcional para todos los componentes de Domus.

### Preparación del entorno

- [x] Inventario del hardware disponible.
- [x] Comprobación del software instalado.
- [x] Instalación y configuración de WSL 2.
- [x] Instalación y configuración de Ubuntu.
- [x] Instalación de Docker Engine.
- [x] Instalación de Docker Compose.
- [x] Configuración de Visual Studio Code con WSL.
- [x] Creación del repositorio GitHub.
- [x] Configuración de las ramas main y develop.
- [x] Instalación de Expo Go en el iPhone.
- [ ] Verificación de Node.js y npm dentro de Ubuntu.
- [ ] Validación de la conectividad entre el iPhone y WSL.

Las actividades de preparación que no impliquen cambios
en el repositorio no consumirán identificadores DOMUS.

### Desarrollo

- [x] Documentación inicial del proyecto.
- [ ] Creación del monorepositorio.
- [ ] Configuración de npm Workspaces.
- [ ] Configuración de TypeScript.
- [ ] Creación de la aplicación móvil.
- [ ] Configuración de Expo Router.
- [ ] Primera ejecución mediante Expo Go.
- [ ] Creación del backend Fastify.
- [ ] Configuración inicial de SQLite.
- [ ] Creación del paquete compartido.
- [ ] Creación del simulador de dispositivos.
- [ ] Configuración inicial de REST API.
- [ ] Configuración inicial de WebSockets.
- [ ] Comunicación entre aplicación móvil y servidor.

### Validaciones de hardware

- [ ] Preparar la Raspberry Pi.
- [ ] Verificar la tarjeta microSD.
- [ ] Validar la arquitectura del sistema operativo.
- [ ] Configurar la conexión de red.
- [ ] Configurar el acceso mediante SSH.
- [ ] Evaluar los recursos disponibles.

Estas validaciones podrán realizarse cuando sea necesario
sin bloquear el desarrollo inicial sobre el ordenador.

### Criterios de finalización

- El monorepositorio está operativo.
- La aplicación móvil se ejecuta en el iPhone.
- El backend responde correctamente.
- SQLite permite almacenar y recuperar información.
- El simulador proporciona dispositivos de prueba.
- La aplicación móvil puede comunicarse con el backend.

### Entregable

Primera versión técnica funcional de Domus.

## 5. Fase 1 - Núcleo del sistema

### Versión objetivo

0.2.0

### Objetivo

Implementar las funcionalidades fundamentales del sistema
y establecer una base segura para el desarrollo posterior.

### Funcionalidades

- [ ] Modelo de datos inicial.
- [ ] Sistema de migraciones.
- [ ] Gestión de usuarios.
- [ ] Autenticación.
- [ ] Autorización.
- [ ] Gestión de sesiones.
- [ ] Renovación y revocación de tokens.
- [ ] Almacenamiento seguro de credenciales.
- [ ] Pantalla de inicio de sesión.
- [ ] Configuración de la conexión con el servidor.
- [ ] Gestión de la vivienda.
- [ ] Gestión de preferencias.
- [ ] Gestión de errores.
- [ ] Sistema de registros.
- [ ] Documentación de la API.
- [ ] Pruebas automatizadas iniciales.

### Criterios de finalización

- El usuario puede iniciar y cerrar sesión.
- Las operaciones protegidas requieren autenticación.
- La vivienda puede configurarse correctamente.
- Los datos persisten tras reiniciar el servidor.
- Los contratos de la API están documentados.
- Las funcionalidades principales disponen de pruebas.

### Entregable

Sistema base con autenticación y persistencia.

## 6. Fase 2 - Control domótico

### Versión objetivo

0.3.0

### Objetivo

Permitir la gestión y el control de dispositivos inteligentes
mediante el proveedor simulado.

### Funcionalidades

- [ ] Modelo común de dispositivos.
- [ ] Modelo de capacidades.
- [ ] Abstracción de proveedores domóticos.
- [ ] Gestión de estancias.
- [ ] Registro de dispositivos.
- [ ] Edición de dispositivos.
- [ ] Eliminación de dispositivos.
- [ ] Asignación de dispositivos a estancias.
- [ ] Gestión de favoritos.
- [ ] Consulta del estado de dispositivos.
- [ ] Encendido y apagado de luces.
- [ ] Regulación de intensidad.
- [ ] Control de enchufes.
- [ ] Actualización de estados mediante WebSockets.
- [ ] Detección de dispositivos no disponibles.
- [ ] Panel principal inicial.
- [ ] Pantallas de detalle de dispositivos.

### Criterios de finalización

- El usuario puede gestionar estancias.
- Los dispositivos pueden registrarse y organizarse.
- Los dispositivos simulados responden a las acciones.
- Los cambios de estado se reflejan en tiempo real.
- La interfaz se adapta a las capacidades de cada dispositivo.
- Los errores de comunicación se gestionan correctamente.

### Entregable

Aplicación domótica funcional con dispositivos simulados.

## 7. Fase 3 - Monitorización

### Versión objetivo

0.4.0

### Objetivo

Incorporar la monitorización ambiental y energética
de la vivienda.

### Funcionalidades

- [ ] Sensores de temperatura simulados.
- [ ] Sensores de humedad simulados.
- [ ] Sensores de potencia simulados.
- [ ] Sensores de consumo energético simulados.
- [ ] Almacenamiento de mediciones.
- [ ] Consulta de datos históricos.
- [ ] Gráficas de temperatura.
- [ ] Gráficas de humedad.
- [ ] Gráficas de consumo energético.
- [ ] Consulta de potencia instantánea.
- [ ] Consulta de consumo diario.
- [ ] Consulta de consumo semanal.
- [ ] Consulta de consumo mensual.
- [ ] Configuración del precio de la energía.
- [ ] Estimación del coste energético.
- [ ] Agregación de datos históricos.
- [ ] Política de retención de datos.
- [ ] Información ambiental en el panel principal.
- [ ] Información energética en el panel principal.

### Criterios de finalización

- Los sensores proporcionan mediciones periódicas.
- Los datos históricos se almacenan correctamente.
- El usuario puede consultar gráficas y estadísticas.
- El coste energético puede estimarse.
- El crecimiento de la base de datos está controlado.
- Las mediciones no disponibles o desactualizadas
  se identifican correctamente.

### Entregable

Sistema de monitorización ambiental y energética.

## 8. Fase 4 - Automatizaciones y escenas

### Versión objetivo

0.5.0

### Objetivo

Permitir que Domus ejecute acciones de forma autónoma
y facilite el control conjunto de dispositivos.

### Funcionalidades

- [ ] Motor de automatizaciones.
- [ ] Gestión de automatizaciones.
- [ ] Activación y desactivación de automatizaciones.
- [ ] Disparadores horarios.
- [ ] Repeticiones por días de la semana.
- [ ] Ejecución de acciones programadas.
- [ ] Condiciones basadas en sensores.
- [ ] Condiciones basadas en estados de dispositivos.
- [ ] Gestión de escenas.
- [ ] Ejecución manual de escenas.
- [ ] Historial de ejecuciones.
- [ ] Gestión de errores de ejecución.
- [ ] Sistema de notificaciones internas.
- [ ] Alertas ambientales.
- [ ] Alertas energéticas.
- [ ] Alertas de disponibilidad de dispositivos.

### Criterios de finalización

- Las automatizaciones pueden configurarse desde la aplicación.
- Las automatizaciones se ejecutan sin depender del teléfono.
- Las escenas permiten controlar varios dispositivos.
- Los errores de ejecución quedan registrados.
- El sistema evita ejecuciones duplicadas.
- Los reinicios no provocan acciones inesperadas.

### Entregable

Sistema domótico con automatizaciones y escenas.

## 9. Fase 5 - Integración con dispositivos reales

### Versión objetivo

0.6.0

### Objetivo

Integrar Home Assistant y sustituir progresivamente
los dispositivos simulados por dispositivos reales.

### Funcionalidades

- [ ] Instalación de Home Assistant en un entorno de prueba.
- [ ] Configuración de la conexión con Home Assistant.
- [ ] Integración mediante REST API.
- [ ] Integración mediante WebSockets.
- [ ] Descubrimiento de dispositivos compatibles.
- [ ] Traducción de entidades al modelo de Domus.
- [ ] Sincronización de estados.
- [ ] Sincronización de disponibilidad.
- [ ] Ejecución de acciones reales.
- [ ] Integración de luces.
- [ ] Integración de enchufes.
- [ ] Integración de sensores ambientales.
- [ ] Integración de sensores energéticos.
- [ ] Validación de dispositivos WiFi.
- [ ] Validación de dispositivos Zigbee.
- [ ] Gestión de errores del proveedor.
- [ ] Recuperación de conexiones.

### Criterios de finalización

- Domus puede comunicarse con Home Assistant.
- Los dispositivos compatibles pueden descubrirse.
- Los dispositivos reales responden a las acciones.
- Los cambios de estado se sincronizan correctamente.
- Los sensores reales proporcionan mediciones.
- Las credenciales de Home Assistant permanecen
  exclusivamente en el servidor.

### Dependencias

La integración con dispositivos reales dependerá del
hardware disponible y de las posibles adquisiciones.

La integración Zigbee podrá requerir un coordinador
compatible adicional.

### Entregable

Domus conectado a dispositivos inteligentes reales.

## 10. Fase 6 - Infraestructura y despliegue

### Versión objetivo

0.7.0

### Objetivo

Preparar un entorno de producción estable y seguro
para el funcionamiento continuo de Domus.

### Funcionalidades

- [ ] Validación definitiva de la Raspberry Pi.
- [ ] Evaluación del almacenamiento disponible.
- [ ] Evaluación del consumo de memoria.
- [ ] Evaluación del rendimiento de CPU.
- [ ] Configuración del sistema operativo.
- [ ] Configuración de Docker Engine.
- [ ] Configuración de Docker Compose.
- [ ] Creación de imágenes de Domus Server.
- [ ] Validación de imágenes ARM64.
- [ ] Configuración de volúmenes persistentes.
- [ ] Configuración de Home Assistant.
- [ ] Configuración de Tailscale.
- [ ] Configuración del acceso local seguro.
- [ ] Configuración del acceso remoto seguro.
- [ ] Configuración del cifrado de comunicaciones.
- [ ] Configuración del arranque automático.
- [ ] Configuración de copias de seguridad.
- [ ] Procedimiento de restauración.
- [ ] Procedimiento de actualización.
- [ ] Procedimiento de recuperación de versiones.
- [ ] Configuración de GitHub Actions.
- [ ] Monitorización del estado del servidor.

### Criterios de finalización

- Los servicios se ejecutan en el hardware de producción.
- Los servicios se recuperan tras reiniciar el sistema.
- Los datos persisten tras actualizar los contenedores.
- El acceso local y remoto es seguro.
- Las copias de seguridad pueden restaurarse.
- El rendimiento es adecuado para el uso doméstico.
- No existen servicios expuestos directamente a Internet.

### Dependencias

La Raspberry Pi 3 Model B deberá superar las pruebas
de rendimiento, memoria y almacenamiento.

Si el hardware inicial no resulta suficiente, se evaluarán
alternativas antes de realizar inversiones.

### Entregable

Infraestructura de producción operativa.

## 11. Fase 7 - Experiencia de usuario

### Versión objetivo

0.8.0

### Objetivo

Mejorar la experiencia de usuario y consolidar el diseño
visual de la aplicación.

### Funcionalidades

- [ ] Definición del sistema de diseño.
- [ ] Consolidación de componentes reutilizables.
- [ ] Rediseño del panel principal.
- [ ] Personalización de estancias.
- [ ] Personalización de dispositivos.
- [ ] Personalización de favoritos.
- [ ] Personalización de escenas.
- [ ] Modo claro.
- [ ] Modo oscuro.
- [ ] Estados de carga.
- [ ] Estados vacíos.
- [ ] Mensajes de error.
- [ ] Indicadores de conexión.
- [ ] Mejoras de navegación.
- [ ] Mejoras de accesibilidad.
- [ ] Optimización de gráficas.
- [ ] Optimización de rendimiento móvil.
- [ ] Autenticación biométrica, si resulta viable.
- [ ] Notificaciones push, si resultan viables.

El diseño básico y la accesibilidad se tendrán en cuenta
desde las primeras fases de desarrollo.

Esta fase se centrará en su consolidación y mejora.

### Criterios de finalización

- La interfaz presenta un diseño consistente.
- Las funcionalidades principales son fáciles de utilizar.
- Los estados de carga y error están correctamente gestionados.
- La aplicación mantiene una navegación fluida.
- La interfaz cumple los criterios de accesibilidad definidos.

### Entregable

Aplicación móvil consolidada y preparada para su uso habitual.

## 12. Fase 8 - Validación y estabilización

### Versión objetivo

0.9.0

### Objetivo

Validar el funcionamiento completo de Domus antes de
publicar su primera versión estable.

### Actividades

- [ ] Revisión de requisitos funcionales.
- [ ] Revisión de requisitos no funcionales.
- [ ] Revisión de requisitos técnicos.
- [ ] Pruebas unitarias.
- [ ] Pruebas de integración.
- [ ] Pruebas de extremo a extremo.
- [ ] Pruebas con dispositivos reales.
- [ ] Pruebas de rendimiento.
- [ ] Pruebas de consumo de memoria.
- [ ] Pruebas de almacenamiento.
- [ ] Pruebas de funcionamiento continuo.
- [ ] Pruebas de pérdida de conexión.
- [ ] Pruebas de reinicio.
- [ ] Pruebas de recuperación de servicios.
- [ ] Pruebas de restauración de copias de seguridad.
- [ ] Pruebas de actualización.
- [ ] Revisión de seguridad.
- [ ] Revisión de dependencias.
- [ ] Corrección de errores.
- [ ] Actualización de documentación.
- [ ] Validación de la distribución de la aplicación móvil.

### Criterios de finalización

- Los requisitos de prioridad alta están implementados.
- Las pruebas principales se ejecutan correctamente.
- No existen errores críticos conocidos.
- El sistema mantiene un funcionamiento estable.
- Los procedimientos de recuperación están validados.
- La documentación refleja el estado real del proyecto.
- Existe un mecanismo viable de distribución de la aplicación.

### Entregable

Versión candidata a la primera publicación estable.

## 13. Fase 9 - Primera versión estable

### Versión objetivo

1.0.0

### Objetivo

Publicar la primera versión estable de Domus para su
utilización habitual en la vivienda.

### Actividades

- [ ] Validación final de requisitos.
- [ ] Validación final de seguridad.
- [ ] Validación final del rendimiento.
- [ ] Preparación de la versión.
- [ ] Actualización de CHANGELOG.md.
- [ ] Actualización de README.md.
- [ ] Actualización de la documentación técnica.
- [ ] Creación de la rama de release.
- [ ] Integración de la versión en main.
- [ ] Creación de la etiqueta Git v1.0.0.
- [ ] Publicación de la versión en GitHub.
- [ ] Despliegue en producción.
- [ ] Distribución de la aplicación móvil.
- [ ] Generación de una copia de seguridad inicial.
- [ ] Validación posterior al despliegue.

### Criterios de finalización

- Domus funciona con dispositivos reales.
- El usuario puede gestionar la vivienda desde el teléfono.
- Las automatizaciones funcionan de forma autónoma.
- La monitorización ambiental y energética está operativa.
- El acceso local y remoto es seguro.
- El sistema puede actualizarse y recuperarse.
- Los requisitos de prioridad alta están validados.
- La documentación está completa y actualizada.

### Entregable

Domus v1.0.0.

## 14. Evolución posterior a la versión 1.0.0

Las siguientes funcionalidades podrán incorporarse
progresivamente después de la primera versión estable.

### Control avanzado de la vivienda

- Climatización.
- Persianas.
- Ventiladores.
- Riego automático.
- Control de electrodomésticos compatibles.
- Sensores de puertas y ventanas.
- Sensores de movimiento.
- Detección de presencia.

### Seguridad doméstica

- Cámaras compatibles.
- Alertas de apertura.
- Alertas de movimiento.
- Modos de presencia y ausencia.
- Simulación de presencia.
- Historial de eventos.

### Gestión energética avanzada

- Comparación de consumos.
- Tarifas eléctricas variables.
- Predicción de consumo.
- Optimización de horarios.
- Monitorización de agua.
- Integración de instalaciones solares.

### Personalización avanzada

- Plano interactivo de la vivienda.
- Paneles personalizados.
- Widgets móviles.
- Aplicación para Apple Watch.
- Paneles táctiles de pared.
- Gestión de varias viviendas.
- Gestión de varios usuarios.

### Integraciones externas

- Amazon Alexa.
- Google Home.
- Apple Home.
- Matter.
- Nuevos proveedores domóticos.

### Inteligencia artificial

- Asistente conversacional.
- Recomendaciones de ahorro energético.
- Detección de comportamientos anómalos.
- Sugerencias de automatizaciones.
- Análisis de patrones ambientales.
- Control mediante lenguaje natural.

Estas funcionalidades no forman parte del alcance
obligatorio de la primera versión estable.

## 15. Hitos principales

| ID | Hito | Versión | Estado |
| --- | --- | --- | --- |
| H-001 | Entorno de desarrollo preparado | 0.1.0 | En curso |
| H-002 | Primera ejecución de la aplicación móvil | 0.1.0 | Pendiente |
| H-003 | Primera comunicación móvil-servidor | 0.1.0 | Pendiente |
| H-004 | Sistema de autenticación operativo | 0.2.0 | Pendiente |
| H-005 | Primer dispositivo simulado controlado | 0.3.0 | Pendiente |
| H-006 | Monitorización ambiental y energética | 0.4.0 | Pendiente |
| H-007 | Primera automatización ejecutada | 0.5.0 | Pendiente |
| H-008 | Primer dispositivo real controlado | 0.6.0 | Pendiente |
| H-009 | Servidor de producción operativo | 0.7.0 | Pendiente |
| H-010 | Acceso remoto seguro operativo | 0.7.0 | Pendiente |
| H-011 | Experiencia de usuario consolidada | 0.8.0 | Pendiente |
| H-012 | Sistema validado y estabilizado | 0.9.0 | Pendiente |
| H-013 | Primera versión estable publicada | 1.0.0 | Pendiente |

Los identificadores de hitos son independientes de los
identificadores de tareas DOMUS.

## 16. Riesgos y dependencias

| Riesgo | Impacto | Estrategia |
| --- | --- | --- |
| Memoria limitada de la Raspberry Pi | Alto | Validar consumo antes del despliegue |
| Almacenamiento de 8 GB | Alto | Evaluar capacidad y crecimiento de datos |
| Presupuesto inicial limitado | Medio | Utilizar dispositivos simulados |
| Incompatibilidad ARM64 | Alto | Validar dependencias e imágenes |
| Dependencia de fabricantes | Medio | Utilizar abstracción de proveedores |
| Distribución de la aplicación iOS | Alto | Evaluar alternativas y posibles costes |
| Crecimiento de datos históricos | Medio | Aplicar retención y agregación |
| Pérdidas de conexión | Medio | Implementar recuperación automática |
| Fallos de almacenamiento | Alto | Realizar copias de seguridad |
| Exposición de servicios | Alto | Aplicar cifrado y acceso restringido |
| Ampliación excesiva del alcance | Alto | Priorizar los requisitos esenciales |

## 17. Gestión de la planificación

La hoja de ruta se revisará periódicamente.

Las modificaciones podrán responder a:

- Nuevas necesidades funcionales.
- Limitaciones técnicas.
- Cambios en el hardware.
- Cambios en las dependencias.
- Resultados de pruebas.
- Disponibilidad de tiempo.
- Disponibilidad económica.
- Problemas de seguridad.

Cada fase deberá desglosarse en tareas dentro de BACKLOG.md.

Las tareas que impliquen modificaciones en el repositorio
utilizarán identificadores DOMUS correlativos.

Las actividades externas al repositorio podrán gestionarse
mediante listas de comprobación independientes.

Los requisitos de REQUIREMENTS.md serán la referencia
para determinar el alcance funcional definitivo.

## 18. Estado actual

Fase activa: Fase 0.

Versión objetivo: 0.1.0.

Tarea activa: DOMUS-0001 - Documentación inicial.

Entorno principal: ordenador de desarrollo con WSL 2.

Hardware de producción: pendiente de validación.

Presupuesto inicial: 0 euros.

El objetivo inmediato es disponer de una aplicación móvil
capaz de comunicarse con el backend y controlar dispositivos
simulados sin necesidad de adquirir hardware adicional.
