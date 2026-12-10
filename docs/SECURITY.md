# Seguridad de Domus

## 1. Introducción

Este documento establece los principios, requisitos,
procedimientos y mecanismos de seguridad del proyecto Domus.

La seguridad deberá considerarse durante todo el ciclo
de vida del proyecto, desde el desarrollo inicial hasta
su despliegue y mantenimiento en producción.

Domus gestionará dispositivos físicos, información personal,
datos de consumo energético y automatizaciones domésticas.

Por tanto, una vulnerabilidad podría afectar tanto a la
privacidad del usuario como al funcionamiento de la vivienda.

## 2. Principios de seguridad

- Seguridad desde el diseño.
- Privacidad desde el diseño.
- Principio de mínimo privilegio.
- Defensa en profundidad.
- Denegación de acceso por defecto.
- Separación de responsabilidades.
- Separación de entornos.
- Validación de datos de entrada.
- Protección de credenciales.
- Minimización de datos personales.
- Prioridad al funcionamiento local.
- Actualización controlada de dependencias.
- Capacidad de recuperación ante incidentes.

La pertenencia a la red local no implicará automáticamente
que un dispositivo o usuario sea de confianza.

## 3. Alcance

La estrategia de seguridad abarcará:

- Aplicación móvil.
- Backend.
- API REST.
- WebSockets.
- Base de datos.
- Home Assistant.
- Dispositivos inteligentes.
- Infraestructura Docker.
- Raspberry Pi.
- Red doméstica.
- Acceso remoto.
- Repositorio GitHub.
- Integración y despliegue continuo.
- Copias de seguridad.
- Dependencias externas.

## 4. Activos que deben protegerse

| Activo | Criticidad |
| --- | --- |
| Credenciales de usuarios | Alta |
| Tokens de autenticación | Alta |
| Credenciales de Home Assistant | Alta |
| Claves SSH | Alta |
| Credenciales de Tailscale | Alta |
| Configuración de red | Alta |
| Base de datos SQLite | Alta |
| Automatizaciones | Alta |
| Control de dispositivos | Alta |
| Copias de seguridad | Alta |
| Información sobre presencia | Alta |
| Datos de consumo energético | Media |
| Mediciones ambientales | Media |
| Registros del sistema | Media |
| Código fuente | Media |

La criticidad podrá revisarse conforme evolucione el sistema.

## 5. Modelo de amenazas

### 5.1. Amenazas identificadas

| ID | Amenaza | Impacto |
| --- | --- | --- |
| TH-001 | Acceso no autorizado a la aplicación | Alto |
| TH-002 | Robo de credenciales | Alto |
| TH-003 | Robo de tokens de sesión | Alto |
| TH-004 | Interceptación de comunicaciones | Alto |
| TH-005 | Ejecución de acciones no autorizadas | Alto |
| TH-006 | Manipulación de automatizaciones | Alto |
| TH-007 | Inyección de código o consultas | Alto |
| TH-008 | Exposición de servicios a Internet | Alto |
| TH-009 | Dependencias vulnerables | Alto |
| TH-010 | Pérdida o corrupción de datos | Alto |
| TH-011 | Compromiso de dispositivos IoT | Alto |
| TH-012 | Publicación accidental de secretos | Alto |
| TH-013 | Acceso físico no autorizado | Alto |
| TH-014 | Denegación de servicio | Medio |
| TH-015 | Fallo de almacenamiento | Alto |
| TH-016 | Actualización comprometida | Alto |
| TH-017 | Pérdida o robo del teléfono | Alto |
| TH-018 | Manipulación de mediciones | Medio |
| TH-019 | Repetición de acciones o peticiones | Alto |
| TH-020 | Compromiso del repositorio | Alto |

### 5.2. Superficies de ataque

- Endpoints HTTP.
- Conexiones WebSocket.
- Formularios de autenticación.
- Integraciones externas.
- Servicios de red.
- Dispositivos IoT.
- Contenedores Docker.
- Dependencias de terceros.
- Archivos de configuración.
- Sistemas de almacenamiento.
- Procesos de actualización.
- Acceso físico al servidor.

El modelo de amenazas deberá revisarse cuando se incorporen
nuevos componentes o funcionalidades.

## 6. Autenticación

### 6.1. Modelo inicial

Domus dispondrá de un sistema de autenticación propio.

La autenticación será independiente de las credenciales
utilizadas por Home Assistant.

Inicialmente se contempla un único usuario administrador.

La arquitectura permitirá incorporar usuarios adicionales
y diferentes permisos en el futuro.

### 6.2. Contraseñas

Las contraseñas deberán:

- Almacenarse mediante funciones de hash específicas
  para contraseñas.
- Utilizar una sal única.
- Admitir contraseñas largas y frases de paso.
- Evitar contraseñas comunes o comprometidas.
- No almacenarse en texto plano.
- No incluirse en registros.
- No transmitirse mediante conexiones sin cifrar
  en producción.

Se propone utilizar Argon2id.

La selección definitiva y sus parámetros deberán validarse
sobre el hardware de producción.

Si existen limitaciones técnicas justificadas, se evaluarán
alternativas seguras como scrypt.

### 6.3. Creación del administrador

La creación del primer usuario administrador se realizará
mediante un procedimiento de inicialización controlado.

No existirán credenciales predeterminadas de producción.

No se habilitará el registro público de usuarios
durante las primeras versiones.

### 6.4. Protección frente a intentos de acceso

Se implementarán mecanismos de:

- Limitación de intentos de autenticación.
- Limitación de peticiones por origen y cuenta.
- Retrasos progresivos cuando proceda.
- Registro de intentos fallidos.
- Detección de comportamientos anómalos.
- Respuestas de error que no revelen información innecesaria.

Las medidas deberán evitar que un tercero pueda bloquear
indefinidamente el acceso legítimo de un usuario.

## 7. Gestión de sesiones

### 7.1. Tokens de acceso

Se propone utilizar tokens de acceso de duración limitada.

Si se utilizan JWT, deberán validarse:

- Firma.
- Algoritmo permitido.
- Fecha de expiración.
- Emisor.
- Audiencia.
- Identidad del usuario.

No se incluirá información sensible en el contenido
de los tokens.

### 7.2. Tokens de renovación

Los tokens de renovación deberán:

- Tener una duración limitada.
- Ser impredecibles.
- Poder revocarse.
- Rotarse cuando se utilicen.
- Almacenarse de forma segura.
- Asociarse a una sesión concreta.

Se almacenará preferentemente una representación
irreversible del token en el servidor.

La reutilización de un token de renovación ya rotado
deberá tratarse como un posible incidente de seguridad.

### 7.3. Duración inicial propuesta

| Elemento | Duración orientativa |
| --- | --- |
| Token de acceso | 15 minutos |
| Token de renovación | 30 días |
| Código de recuperación temporal | 15 minutos |

Estos valores son provisionales y deberán validarse
durante la implementación.

### 7.4. Revocación

Las sesiones deberán poder invalidarse ante:

- Cierre de sesión.
- Cambio de contraseña.
- Pérdida del teléfono.
- Detección de actividad sospechosa.
- Compromiso de credenciales.
- Revocación manual.

La estrategia deberá contemplar la invalidación de los
tokens de acceso todavía vigentes cuando sea necesario.

## 8. Autorización

La autenticación no será suficiente para permitir
la ejecución de cualquier operación.

El servidor deberá comprobar que el usuario dispone
de los permisos necesarios para cada acción.

### 8.1. Roles previstos

| Rol | Responsabilidad |
| --- | --- |
| ADMIN | Administración completa del sistema |
| USER | Gestión y control autorizado de dispositivos |
| VIEWER | Consulta de información autorizada |

Inicialmente se implementará el rol ADMIN.

Los roles adicionales se incorporarán cuando exista
una necesidad funcional.

### 8.2. Principios de autorización

- Denegar operaciones por defecto.
- Comprobar permisos en el servidor.
- No confiar en controles visuales del cliente.
- Validar el acceso a cada recurso.
- Aplicar el principio de mínimo privilegio.
- Registrar operaciones administrativas relevantes.

Los identificadores de recursos no constituirán
por sí mismos mecanismos de autorización.

## 9. Seguridad de la aplicación móvil

### 9.1. Almacenamiento seguro

Se propone utilizar Expo SecureStore para almacenar
las credenciales de sesión.

No deberán almacenarse tokens sensibles mediante:

- AsyncStorage sin protección adicional.
- Archivos de configuración públicos.
- Variables públicas de Expo.
- Código fuente.
- Registros de depuración.

Las contraseñas no deberán conservarse en el teléfono
después del proceso de autenticación.

### 9.2. Protección de la sesión

La aplicación deberá:

- Gestionar la expiración de tokens.
- Eliminar credenciales al cerrar sesión.
- Gestionar sesiones revocadas.
- Evitar mostrar información protegida sin autenticación.
- Identificar errores de conexión.
- Evitar almacenar información sensible innecesaria.

### 9.3. Autenticación biométrica

Se evaluará la incorporación de:

- Face ID.
- Touch ID.
- Otros mecanismos compatibles.

La autenticación biométrica podrá utilizarse para
proteger el acceso local a la aplicación.

No sustituirá la autenticación ni la autorización
realizadas por el servidor.

### 9.4. Distribución

Expo Go se utilizará únicamente como herramienta
de desarrollo.

La distribución definitiva deberá garantizar:

- Integridad de la aplicación.
- Firma de las compilaciones.
- Protección de certificados.
- Actualizaciones controladas.
- Compatibilidad con los mecanismos de seguridad nativos.

## 10. Seguridad de la API REST

### 10.1. Validación de entradas

Todas las entradas deberán validarse en el servidor.

Se validarán:

- Parámetros de ruta.
- Parámetros de consulta.
- Cabeceras relevantes.
- Cuerpos de peticiones.
- Tipos de datos.
- Longitudes.
- Rangos numéricos.
- Valores permitidos.
- Formatos esperados.

Se utilizarán esquemas de validación compatibles
con Fastify.

### 10.2. Protección frente a inyecciones

- Utilizar consultas parametrizadas.
- Evitar concatenar entradas en consultas SQL.
- Evitar ejecutar comandos construidos con datos externos.
- Validar rutas de archivos.
- Evitar evaluaciones dinámicas de código.
- Restringir operaciones sobre el sistema de archivos.

### 10.3. Limitación de peticiones

Se establecerán límites para:

- Autenticación.
- Consultas frecuentes.
- Acciones sobre dispositivos.
- Operaciones administrativas.
- Tamaño de peticiones.
- Conexiones simultáneas.

Los límites definitivos se determinarán mediante
pruebas de rendimiento y seguridad.

### 10.4. Gestión de errores

Las respuestas de error no deberán revelar:

- Contraseñas.
- Tokens.
- Claves privadas.
- Consultas SQL internas.
- Trazas completas de ejecución.
- Rutas internas innecesarias.
- Configuraciones sensibles.

Los detalles técnicos se conservarán únicamente
en registros internos protegidos.

### 10.5. CORS

Cuando resulte necesario, CORS se configurará mediante
una lista explícita de orígenes permitidos.

No se utilizarán configuraciones indiscriminadas
en producción.

CORS no se considerará un mecanismo de autenticación
ni una protección suficiente frente a clientes nativos.

### 10.6. Documentación de la API

La documentación OpenAPI deberá reflejar:

- Mecanismos de autenticación.
- Permisos necesarios.
- Esquemas de entrada y salida.
- Códigos de error.
- Restricciones aplicables.

La documentación interactiva no se expondrá
públicamente en producción.

## 11. Seguridad de WebSockets

Las conexiones WebSocket deberán:

- Estar autenticadas.
- Utilizar comunicaciones cifradas en producción.
- Validar los mensajes recibidos.
- Comprobar los permisos de suscripción.
- Limitar el tamaño de los mensajes.
- Limitar la frecuencia de mensajes.
- Limitar las conexiones simultáneas.
- Detectar conexiones inactivas.
- Gestionar la expiración de las sesiones.
- Cerrar conexiones asociadas a sesiones revocadas.

No se incluirán tokens de larga duración en URLs
ni en parámetros susceptibles de quedar registrados.

Tras una reconexión se comprobará nuevamente
la autenticación y el estado de la sesión.

Los eventos solo se enviarán a clientes autorizados
para recibirlos.

## 12. Seguridad de las comunicaciones

### 12.1. Entorno de desarrollo

Durante las primeras fases podrá utilizarse HTTP
y WebSockets sin cifrar exclusivamente para:

- Desarrollo local.
- Datos simulados.
- Redes de prueba controladas.
- Validaciones temporales.

No se utilizarán credenciales reales de producción
en estas comunicaciones.

### 12.2. Entorno de producción

Las comunicaciones de producción deberán protegerse
mediante mecanismos de cifrado adecuados.

Se utilizarán preferentemente:

- HTTPS.
- WSS.
- TLS 1.2 o superior.
- Tailscale para conectividad privada.

Los certificados deberán validarse correctamente.

No se deshabilitará la validación de certificados
para solucionar problemas de conectividad.

### 12.3. Acceso local

El acceso desde la red doméstica deberá:

- Requerir autenticación.
- Limitarse a los servicios necesarios.
- Utilizar comunicaciones protegidas.
- Restringirse mediante reglas de red cuando proceda.

### 12.4. Acceso remoto

El acceso remoto se realizará inicialmente mediante
Tailscale.

No se abrirán puertos directamente a Internet
para acceder a Domus.

No se utilizarán servicios de túnel de desarrollo
como mecanismos de acceso remoto de producción.

## 13. Seguridad de Tailscale

La configuración deberá contemplar:

- Dispositivos autorizados.
- Identidades autorizadas.
- Reglas de acceso de mínimo privilegio.
- Revocación de dispositivos.
- Protección de la cuenta mediante MFA.
- Revisión de dispositivos conectados.
- Protección de claves de autenticación.
- Actualización del software.

No se habilitará Tailscale Funnel para exponer
Domus públicamente.

La conexión mediante Tailscale no sustituirá
la autenticación propia de Domus.

Las reglas de acceso deberán limitar los servicios
que cada dispositivo puede utilizar.

## 14. Seguridad de Home Assistant

### 14.1. Credenciales

Las credenciales de Home Assistant:

- Permanecerán exclusivamente en el servidor.
- No se incluirán en la aplicación móvil.
- No se almacenarán en Git.
- No aparecerán en registros.
- Deberán poder revocarse y sustituirse.

### 14.2. Cuenta de integración

Se utilizará una cuenta dedicada para la integración
cuando resulte viable.

Se asignarán los menores privilegios que permitan
realizar las operaciones necesarias.

Las limitaciones de permisos de Home Assistant
deberán evaluarse durante la integración.

### 14.3. Control de operaciones

Domus no expondrá directamente todas las operaciones
disponibles en Home Assistant.

El backend deberá:

- Validar las acciones solicitadas.
- Comprobar las capacidades del dispositivo.
- Comprobar los permisos del usuario.
- Limitar las operaciones permitidas.
- Gestionar los errores de integración.
- Registrar las acciones relevantes.

### 14.4. Exposición de servicios

Home Assistant no deberá estar accesible directamente
desde Internet.

Su acceso se limitará a los componentes y usuarios
autorizados.

## 15. Seguridad de los dispositivos IoT

Antes de incorporar un dispositivo se evaluará:

- Seguridad del fabricante.
- Disponibilidad de actualizaciones.
- Dependencia de servicios externos.
- Posibilidad de funcionamiento local.
- Mecanismos de autenticación.
- Protección de las comunicaciones.
- Historial de vulnerabilidades conocidas.
- Posibilidad de modificar credenciales predeterminadas.

Cuando resulte viable:

- Se modificarán las credenciales predeterminadas.
- Se deshabilitarán servicios innecesarios.
- Se limitará el acceso a Internet.
- Se utilizará una red IoT independiente.
- Se restringirá el acceso a otros dispositivos de la red.

La segmentación deberá permitir las comunicaciones
necesarias para el descubrimiento y funcionamiento
de las integraciones autorizadas.

## 16. Seguridad de automatizaciones

Las automatizaciones deberán:

- Validar sus acciones.
- Comprobar las capacidades de los dispositivos.
- Respetar los límites físicos del hardware.
- Evitar ejecuciones duplicadas.
- Evitar bucles de ejecución.
- Gestionar errores parciales.
- Registrar resultados.
- Permitir su desactivación.
- Gestionar reinicios de forma segura.

Las acciones potencialmente peligrosas podrán requerir
confirmación adicional o quedar expresamente prohibidas.

Domus no deberá utilizarse como único mecanismo
de protección contra incendios, intrusiones,
sobrecalentamientos u otros riesgos físicos.

Las automatizaciones no sustituirán sistemas de
seguridad certificados.

## 17. Seguridad de SQLite

La base de datos deberá:

- Almacenarse fuera del repositorio.
- Disponer de permisos de acceso restringidos.
- Ser accesible únicamente por servicios autorizados.
- Utilizar consultas parametrizadas.
- Disponer de migraciones controladas.
- Disponer de copias de seguridad.
- Contar con procedimientos de restauración.
- Aplicar políticas de retención de datos.

SQLite no se expondrá mediante un servicio de red.

SQLite no proporciona cifrado transparente de todos
sus datos por defecto.

Se evaluará el cifrado en reposo cuando resulte
necesario y compatible con el hardware disponible.

Los datos sensibles deberán minimizarse incluso
cuando exista cifrado de almacenamiento.

## 18. Gestión de secretos

### 18.1. Información considerada secreta

- Contraseñas.
- Tokens de autenticación.
- Tokens de Home Assistant.
- Claves privadas SSH.
- Claves de firma.
- Credenciales de Tailscale.
- Certificados privados.
- Credenciales de servicios externos.
- Claves de cifrado.
- Contraseñas de red.

### 18.2. Archivos de configuración

Los secretos podrán gestionarse mediante:

- Variables de entorno.
- Archivos protegidos fuera del repositorio.
- Mecanismos de secretos de la infraestructura.
- GitHub Actions Secrets cuando proceda.

Los archivos .env.example solo contendrán valores
de ejemplo o configuraciones no sensibles.

### 18.3. Control de versiones

No deberán publicarse:

- Archivos .env reales.
- Bases de datos reales.
- Claves privadas.
- Copias de seguridad.
- Certificados privados.
- Configuraciones sensibles de Home Assistant.
- Registros que contengan información sensible.

La configuración de .gitignore no sustituye
la revisión de los cambios antes de cada commit.

### 18.4. Exposición accidental

Si un secreto se publica accidentalmente:

1. Revocar o rotar inmediatamente la credencial.
2. Identificar los servicios afectados.
3. Revisar posibles accesos no autorizados.
4. Eliminar el secreto de los archivos afectados.
5. Evaluar la limpieza del historial de Git.
6. Actualizar las configuraciones necesarias.
7. Documentar el incidente.

Eliminar un secreto del último commit no garantiza
que haya desaparecido del historial del repositorio.

## 19. Seguridad de Docker

### 19.1. Contenedores

Los contenedores deberán:

- Utilizar imágenes de procedencia conocida.
- Utilizar versiones controladas.
- Ejecutarse sin privilegios de administrador
  cuando sea posible.
- Evitar el modo privilegiado.
- Exponer únicamente los puertos necesarios.
- Limitar el acceso a volúmenes.
- Limitar capacidades del sistema.
- Disponer de mecanismos de comprobación de estado.
- Aplicar límites de recursos cuando proceda.

### 19.2. Imágenes

Las imágenes deberán:

- Contener únicamente dependencias necesarias.
- Evitar herramientas innecesarias en producción.
- No contener credenciales.
- Construirse mediante procesos reproducibles.
- Revisarse frente a vulnerabilidades conocidas.
- Ser compatibles con la arquitectura de destino.

### 19.3. Docker Engine

No se expondrá la API de Docker a redes no autorizadas.

No se montará el socket de Docker dentro de los
contenedores salvo necesidad excepcional justificada.

El acceso al grupo docker se considerará equivalente
a disponer de privilegios elevados sobre el sistema.

Inicialmente se utilizará sudo para administrar Docker.

## 20. Seguridad de la Raspberry Pi

### 20.1. Sistema operativo

El servidor deberá disponer de:

- Sistema operativo compatible y mantenido.
- Actualizaciones de seguridad.
- Usuario de administración identificado.
- Contraseñas seguras.
- Servicios innecesarios deshabilitados.
- Permisos de archivos adecuados.
- Configuración de red controlada.
- Registros de actividad relevantes.

### 20.2. Acceso SSH

Se priorizará la autenticación mediante claves SSH.

La configuración definitiva deberá contemplar:

- Deshabilitar el acceso directo como root.
- Restringir usuarios autorizados.
- Deshabilitar la autenticación mediante contraseña
  cuando las claves hayan sido verificadas.
- Limitar el acceso mediante reglas de red.
- Proteger las claves privadas.
- Revocar claves que ya no sean necesarias.

No se deshabilitará un método de acceso hasta comprobar
que existe una alternativa funcional y segura.

### 20.3. Seguridad física

La Raspberry Pi deberá instalarse en una ubicación:

- Protegida frente a accesos no autorizados.
- Protegida frente a desconexiones accidentales.
- Adecuadamente ventilada.
- Con alimentación estable.
- Accesible para mantenimiento autorizado.

Se tendrá en cuenta que el acceso físico a la microSD
podría permitir la extracción de datos.

## 21. Seguridad de red

### 21.1. Servicios previstos

| Servicio | Puerto habitual | Acceso previsto |
| --- | --- | --- |
| Domus Server | 3000 | Clientes autorizados |
| Home Assistant | 8123 | Red privada autorizada |
| SSH | 22 | Administración autorizada |
| Expo Metro | 8081 | Solo desarrollo |
| SQLite | No aplica | Acceso local del backend |

Los puertos indicados son configurables.

Los puertos internos no deberán publicarse
automáticamente en todas las interfaces de red.

### 21.2. Firewall

Se establecerán reglas que permitan únicamente
las comunicaciones necesarias.

La configuración deberá tener en cuenta las reglas
de red generadas por Docker y Tailscale.

No se asumirá que configurar un firewall del sistema
es suficiente para restringir todos los puertos
publicados por Docker.

### 21.3. Router

Se evitarán:

- Redirecciones innecesarias de puertos.
- Exposición de interfaces administrativas.
- Credenciales predeterminadas.
- Apertura automática de puertos para Domus.
- Configuraciones inseguras de acceso remoto.

Se evaluará la desactivación de UPnP cuando resulte
compatible con las necesidades de la vivienda.

## 22. Seguridad del repositorio GitHub

El repositorio será privado inicialmente.

Se recomienda:

- Activar autenticación multifactor.
- Proteger las ramas main y develop.
- Integrar cambios mediante Pull Requests.
- Revisar los cambios antes de integrarlos.
- Evitar publicar secretos.
- Limitar permisos de colaboradores.
- Revisar aplicaciones autorizadas.
- Revisar claves SSH y tokens de acceso.
- Activar alertas de dependencias vulnerables
  cuando estén disponibles.
- Activar mecanismos de detección de secretos
  cuando estén disponibles.

La disponibilidad de determinadas protecciones
dependerá de las características del plan de GitHub.

## 23. Seguridad de GitHub Actions

Los workflows deberán:

- Utilizar permisos mínimos.
- Evitar exponer secretos en registros.
- Utilizar acciones de procedencia conocida.
- Fijar acciones externas a referencias verificadas,
  preferentemente commits completos.
- Evitar ejecutar código no confiable con secretos.
- Validar dependencias.
- Ejecutar pruebas automatizadas.
- Validar compilaciones.
- Proteger los procesos de despliegue.

Los despliegues de producción deberán disponer
de mecanismos de autorización y recuperación.

No se almacenarán credenciales directamente
en los archivos YAML de los workflows.

## 24. Gestión de dependencias

Se mantendrá un inventario de dependencias
mediante los archivos de configuración del proyecto.

Se realizarán comprobaciones periódicas de:

- Vulnerabilidades conocidas.
- Dependencias obsoletas.
- Dependencias sin mantenimiento.
- Compatibilidad de versiones.
- Licencias.
- Dependencias innecesarias.

Comando inicial previsto:

```bash
npm audit
```

Las actualizaciones deberán revisarse antes
de incorporarse al proyecto.

No se aplicarán automáticamente correcciones
forzadas que puedan introducir incompatibilidades.

Las dependencias deberán instalarse mediante
versiones reproducibles y archivos lock.

## 25. Registros y auditoría

### 25.1. Eventos relevantes

Se registrarán, cuando proceda:

- Inicios de sesión.
- Intentos de autenticación fallidos.
- Cierres de sesión.
- Revocaciones de sesiones.
- Cambios de contraseña.
- Cambios de configuración.
- Operaciones administrativas.
- Ejecución de automatizaciones.
- Acciones sobre dispositivos.
- Errores de integración.
- Reinicios de servicios.
- Fallos de seguridad.
- Actualizaciones del sistema.

### 25.2. Información prohibida

Los registros no deberán contener:

- Contraseñas.
- Tokens completos.
- Claves privadas.
- Cabeceras de autorización completas.
- Secretos de configuración.
- Información personal innecesaria.

### 25.3. Conservación

Se aplicarán mecanismos de:

- Rotación de registros.
- Limitación de tamaño.
- Retención configurable.
- Eliminación controlada.
- Protección frente a accesos no autorizados.

La política definitiva dependerá de las necesidades
de auditoría y del almacenamiento disponible.

## 26. Privacidad

### 26.1. Principios

Domus deberá:

- Recopilar únicamente los datos necesarios.
- Priorizar el procesamiento local.
- Evitar compartir datos con terceros innecesariamente.
- Limitar el almacenamiento de información personal.
- Permitir eliminar información cuando proceda.
- Proteger los datos almacenados.
- Informar sobre las integraciones externas utilizadas.

### 26.2. Información especialmente relevante

Los datos domóticos pueden revelar:

- Horarios de presencia y ausencia.
- Rutinas domésticas.
- Hábitos de consumo.
- Patrones de actividad.
- Uso de electrodomésticos.
- Características de la vivienda.

Estos datos deberán tratarse como información privada.

### 26.3. Servicios externos

Las integraciones que utilicen servicios externos
deberán evaluarse antes de incorporarse.

Se tendrá en cuenta:

- Información transmitida.
- Finalidad del tratamiento.
- Dependencia del proveedor.
- Ubicación del procesamiento.
- Política de privacidad.
- Posibilidad de funcionamiento local.

## 27. Copias de seguridad

### 27.1. Información que deberá protegerse

- Base de datos SQLite.
- Configuración de Domus.
- Configuración de Home Assistant.
- Automatizaciones.
- Escenas.
- Preferencias.
- Información necesaria para recuperar el sistema.

### 27.2. Estrategia inicial

Se propone realizar:

- Copias diarias automatizadas.
- Copias previas a actualizaciones.
- Copias previas a migraciones relevantes.
- Copias externas al almacenamiento principal.
- Pruebas periódicas de restauración.

La frecuencia y retención definitivas dependerán
del volumen de datos y de los recursos disponibles.

### 27.3. Protección de copias

Las copias de seguridad deberán:

- Disponer de permisos restringidos.
- Protegerse mediante cifrado cuando contengan
  información sensible.
- Almacenarse fuera de la microSD principal.
- Verificarse periódicamente.
- Eliminarse de forma controlada.

Las claves necesarias para restaurar las copias
deberán conservarse de forma segura e independiente.

### 27.4. Consistencia de SQLite

Las copias de SQLite deberán realizarse mediante
procedimientos que garanticen su consistencia.

No se copiará indiscriminadamente una base de datos
activa mientras se realizan operaciones de escritura.

Se utilizarán mecanismos de backup compatibles
con SQLite o procedimientos de parada controlada.

## 28. Recuperación ante desastres

Se establecerán procedimientos para recuperar
el sistema ante:

- Fallo de la microSD.
- Corrupción de la base de datos.
- Fallo de la Raspberry Pi.
- Actualización fallida.
- Pérdida de configuraciones.
- Eliminación accidental de información.
- Compromiso de credenciales.
- Pérdida del teléfono.
- Fallo de Home Assistant.

### 28.1. Objetivos iniciales

| Indicador | Objetivo orientativo |
| --- | --- |
| RPO | 24 horas |
| RTO | 4 horas |

RPO representa la pérdida máxima de datos prevista.

RTO representa el tiempo objetivo de recuperación.

Estos objetivos son provisionales y no constituyen
garantías hasta validar los procedimientos reales.

## 29. Gestión de incidentes

Ante un posible incidente se seguirá este procedimiento:

1. Identificar el incidente.
2. Evaluar su alcance.
3. Contener el acceso o servicio afectado.
4. Desactivar automatizaciones peligrosas si procede.
5. Revocar las credenciales comprometidas.
6. Preservar registros relevantes.
7. Identificar y corregir la causa.
8. Restaurar los servicios de forma controlada.
9. Verificar la integridad del sistema.
10. Documentar las medidas adoptadas.
11. Revisar las medidas preventivas.

La seguridad física de las personas y de la vivienda
tendrá prioridad sobre la disponibilidad del sistema.

## 30. Comunicación de vulnerabilidades

Las vulnerabilidades no deberán publicarse
directamente mediante incidencias públicas
que incluyan información sensible.

Se utilizará un canal privado de comunicación
con el responsable del proyecto.

Cuando el proyecto disponga de un procedimiento
definitivo de comunicación, se actualizará
este documento.

No se realizarán pruebas de seguridad contra
sistemas de terceros sin autorización.

## 31. Pruebas de seguridad

Se deberán realizar pruebas de:

- Autenticación.
- Autorización.
- Expiración de tokens.
- Revocación de sesiones.
- Renovación de tokens.
- Validación de entradas.
- Limitación de peticiones.
- Acceso a recursos no autorizados.
- Protección frente a inyecciones.
- Seguridad de WebSockets.
- Protección de credenciales.
- Configuración de contenedores.
- Exposición de servicios.
- Acceso remoto.
- Recuperación de copias de seguridad.
- Seguridad de automatizaciones.
- Dependencias vulnerables.

Las pruebas deberán incorporarse progresivamente
durante el desarrollo.

## 32. Seguridad por fases

| Fase | Medidas principales |
| --- | --- |
| 0 | Protección del repositorio y aislamiento de DEV |
| 1 | Autenticación, autorización y sesiones |
| 2 | Validación de acciones sobre dispositivos |
| 3 | Protección de mediciones e históricos |
| 4 | Seguridad de automatizaciones |
| 5 | Protección de integraciones reales |
| 6 | Seguridad de red, Docker y acceso remoto |
| 7 | Protección de la aplicación móvil |
| 8 | Auditoría y pruebas de seguridad |
| 9 | Validación final de producción |

La seguridad no se reservará exclusivamente
para las últimas fases del proyecto.

## 33. Checklist previa a producción

### Aplicación móvil

- [ ] Almacenamiento seguro de tokens.
- [ ] Gestión de expiración de sesiones.
- [ ] Gestión de sesiones revocadas.
- [ ] Ausencia de credenciales en el código.
- [ ] Validación de certificados.
- [ ] Distribución mediante compilaciones autorizadas.

### Backend

- [ ] Autenticación implementada.
- [ ] Autorización implementada.
- [ ] Contraseñas protegidas mediante hash.
- [ ] Tokens de acceso con expiración.
- [ ] Tokens de renovación revocables.
- [ ] Validación de entradas.
- [ ] Limitación de peticiones.
- [ ] Gestión segura de errores.
- [ ] Consultas parametrizadas.
- [ ] WebSockets autenticados.

### Infraestructura

- [ ] Sistema operativo actualizado.
- [ ] Servicios innecesarios deshabilitados.
- [ ] Docker configurado de forma segura.
- [ ] Permisos de archivos revisados.
- [ ] Acceso SSH protegido.
- [ ] Firewall configurado.
- [ ] Comunicaciones cifradas.
- [ ] Tailscale configurado.
- [ ] Ausencia de puertos expuestos a Internet.

### Integraciones

- [ ] Credenciales de Home Assistant protegidas.
- [ ] Acciones de dispositivos validadas.
- [ ] Dispositivos compatibles verificados.
- [ ] Automatizaciones seguras.
- [ ] Integraciones externas evaluadas.

### Datos

- [ ] Base de datos protegida.
- [ ] Política de retención definida.
- [ ] Copias de seguridad configuradas.
- [ ] Copias externas disponibles.
- [ ] Restauración validada.
- [ ] Registros sin información sensible.

### Repositorio

- [ ] Repositorio privado.
- [ ] Autenticación multifactor.
- [ ] Ausencia de secretos publicados.
- [ ] Dependencias revisadas.
- [ ] Workflows revisados.
- [ ] Protecciones de ramas evaluadas.

## 34. Decisiones de seguridad

| ID | Decisión |
| --- | --- |
| SEC-001 | Priorizar el funcionamiento local |
| SEC-002 | No exponer servicios directamente a Internet |
| SEC-003 | Utilizar Tailscale para el acceso remoto |
| SEC-004 | Implementar autenticación propia |
| SEC-005 | Utilizar tokens de duración limitada |
| SEC-006 | Proteger contraseñas mediante hash seguro |
| SEC-007 | Utilizar almacenamiento seguro en el móvil |
| SEC-008 | Mantener secretos fuera del repositorio |
| SEC-009 | Centralizar el acceso mediante el backend |
| SEC-010 | Mantener credenciales de Home Assistant en el servidor |
| SEC-011 | Validar todas las entradas externas |
| SEC-012 | Aplicar el principio de mínimo privilegio |
| SEC-013 | Mantener copias de seguridad externas |
| SEC-014 | Separar los entornos DEV, PRE y PRO |
| SEC-015 | Revisar periódicamente las dependencias |
| SEC-016 | No utilizar Expo Go en producción |
| SEC-017 | No sustituir mecanismos físicos de seguridad |
| SEC-018 | Utilizar comunicaciones cifradas en producción |

## 35. Referencias

- OWASP Top 10:
  https://owasp.org/www-project-top-ten/

- OWASP API Security:
  https://owasp.org/www-project-api-security/

- OWASP Mobile Application Security:
  https://mas.owasp.org/

- OWASP Cheat Sheet Series:
  https://cheatsheetseries.owasp.org/

- Fastify:
  https://fastify.dev/docs/latest/

- Expo SecureStore:
  https://docs.expo.dev/versions/latest/sdk/securestore/

- Docker:
  https://docs.docker.com/engine/security/

- Tailscale:
  https://tailscale.com/kb/

- Home Assistant:
  https://www.home-assistant.io/docs/

- GitHub Security:
  https://docs.github.com/en/code-security

- SQLite:
  https://www.sqlite.org/backup.html

## 36. Validaciones pendientes

- Selección definitiva del algoritmo de hash.
- Parámetros de seguridad compatibles con la Raspberry Pi.
- Implementación de autenticación.
- Estrategia definitiva de tokens.
- Estrategia de revocación de sesiones.
- Configuración de HTTPS y WSS.
- Gestión de certificados.
- Configuración de Tailscale.
- Configuración de reglas de acceso.
- Configuración del firewall.
- Seguridad de Home Assistant.
- Cifrado de datos en reposo.
- Política de retención.
- Política de copias de seguridad.
- Procedimientos de recuperación.
- Configuración de GitHub Actions.
- Protecciones disponibles en GitHub.
- Distribución segura de la aplicación iOS.
- Pruebas de seguridad.
- Auditoría previa a producción.

## 37. Estado actual

La estrategia de seguridad inicial está definida.

El proyecto se encuentra en la fase de preparación
y desarrollo de su base técnica.

Actualmente no existe un entorno de producción operativo.

Las medidas descritas representan requisitos y decisiones
de diseño pendientes de implementación y validación.

No deberá considerarse que Domus es un sistema seguro
para producción hasta completar las comprobaciones
correspondientes.
