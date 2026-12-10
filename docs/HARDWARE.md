# Hardware de Domus

## 1. Introducción

Este documento recoge el inventario de hardware del proyecto,
sus características técnicas, limitaciones, requisitos de
compatibilidad y posibles ampliaciones.

El objetivo es aprovechar los recursos disponibles y evitar
inversiones económicas innecesarias durante las primeras
fases de desarrollo.

## 2. Estrategia de adquisición

La adquisición de hardware seguirá los siguientes principios:

- Aprovechar el hardware disponible.
- Desarrollar inicialmente mediante dispositivos simulados.
- Validar las necesidades antes de realizar compras.
- Priorizar dispositivos compatibles con Home Assistant.
- Priorizar dispositivos con funcionamiento local.
- Evitar dependencias innecesarias de servicios en la nube.
- Evitar suscripciones obligatorias.
- Priorizar la interoperabilidad.
- Considerar el consumo energético.
- Considerar la seguridad y la privacidad.
- Ampliar el sistema progresivamente.

El presupuesto inicial de desarrollo será de 0 euros.

## 3. Inventario actual

| ID | Hardware | Cantidad | Estado |
| --- | --- | --- | --- |
| HW-001 | Ordenador Windows | 1 | Operativo |
| HW-002 | Raspberry Pi 3 Model B | 1 | Pendiente de validación |
| HW-003 | Tarjeta microSD de 8 GB | 1 | Pendiente de validación |
| HW-004 | Fuente de alimentación | 1 | Pendiente de validación |
| HW-005 | iPhone | 1 | Operativo |

El inventario se actualizará conforme se incorporen
nuevos componentes.

Los identificadores HW son independientes de los
identificadores de tareas DOMUS.

## 4. Ordenador de desarrollo

### 4.1. Finalidad

El ordenador será el entorno principal de desarrollo
durante las primeras fases del proyecto.

Permitirá:

- Desarrollar la aplicación móvil.
- Desarrollar el backend.
- Ejecutar contenedores Docker.
- Ejecutar dispositivos simulados.
- Ejecutar pruebas automatizadas.
- Gestionar el repositorio.
- Validar integraciones.
- Preparar imágenes de despliegue.
- Administrar remotamente la Raspberry Pi.

### 4.2. Configuración actual

| Característica | Valor |
| --- | --- |
| Sistema anfitrión | Windows |
| Entorno Linux | WSL 2 |
| Distribución | Ubuntu |
| Arquitectura | x86_64 |
| Editor | Visual Studio Code |
| Contenedores | Docker Engine |

### 4.3. Características pendientes de registrar

- Modelo del procesador.
- Número de núcleos.
- Memoria RAM.
- Capacidad de almacenamiento.
- Espacio de almacenamiento disponible.
- Características de conectividad.

No se considera necesaria una ampliación del ordenador
para comenzar el desarrollo.

## 5. Raspberry Pi 3 Model B

### 5.1. Características técnicas

| Característica | Especificación |
| --- | --- |
| Modelo | Raspberry Pi 3 Model B |
| SoC | Broadcom BCM2837 |
| Procesador | ARM Cortex-A53 |
| Núcleos | 4 |
| Frecuencia | 1,2 GHz |
| Arquitectura del procesador | ARM de 64 bits |
| Memoria RAM | 1 GB |
| Almacenamiento | microSD |
| Ethernet | 10/100 Mbps |
| WiFi | 802.11 b/g/n de 2,4 GHz |
| Bluetooth | Bluetooth 4.1 / BLE |
| USB | 4 puertos USB 2.0 |
| GPIO | 40 pines |
| Salida de vídeo | HDMI |
| Alimentación | Micro USB |
| Alimentación recomendada | 5,1 V / 2,5 A |

### 5.2. Finalidad prevista

La Raspberry Pi actuará inicialmente como candidata
a servidor domótico de producción.

Sus responsabilidades previstas serán:

- Ejecutar Domus Server.
- Gestionar la base de datos SQLite.
- Ejecutar automatizaciones.
- Gestionar escenas.
- Almacenar datos históricos.
- Comunicarse con Home Assistant.
- Gestionar el acceso remoto mediante Tailscale.
- Mantener los servicios activos de forma continua.
- Facilitar la administración remota.

La ejecución simultánea de todos los servicios estará
condicionada por los resultados de las pruebas.

### 5.3. Ventajas

- Hardware disponible sin coste adicional.
- Bajo consumo eléctrico.
- Tamaño reducido.
- Ausencia de componentes mecánicos.
- Compatibilidad con sistemas Linux.
- Conectividad Ethernet y WiFi.
- Procesador compatible con sistemas de 64 bits.
- Amplia comunidad de usuarios.

### 5.4. Limitaciones

- Memoria RAM limitada a 1 GB.
- Procesador de rendimiento reducido.
- Almacenamiento mediante microSD.
- Conectividad Ethernet limitada a 100 Mbps.
- Puertos USB 2.0.
- WiFi limitado a la banda de 2,4 GHz.
- Posibles limitaciones térmicas.
- Posible desgaste de la tarjeta microSD.
- Capacidad limitada para ejecutar múltiples servicios.
- Ausencia de coordinador Zigbee integrado.
- Ausencia de controlador Z-Wave integrado.
- Ausencia de radio Thread integrada.

### 5.5. Sistema operativo previsto

Se evaluará Raspberry Pi OS Lite de 64 bits.

Se priorizará un sistema operativo sin entorno gráfico
para reducir el consumo de recursos.

La compatibilidad con las versiones seleccionadas de
Node.js, Docker y Home Assistant deberá verificarse
antes del despliegue.

### 5.6. Conectividad recomendada

Se priorizará una conexión Ethernet cuando sea posible.

Ventajas:

- Mayor estabilidad.
- Menor dependencia de la cobertura WiFi.
- Menor exposición a interferencias inalámbricas.
- Mayor previsibilidad de la conexión.

La conexión WiFi podrá utilizarse cuando no exista
una alternativa mediante cable.

### 5.7. Estado actual

- [x] Hardware disponible.
- [ ] Comprobación física.
- [ ] Comprobación de alimentación.
- [ ] Comprobación de arranque.
- [ ] Instalación del sistema operativo.
- [ ] Configuración de red.
- [ ] Configuración de SSH.
- [ ] Validación de arquitectura ARM64.
- [ ] Validación de memoria.
- [ ] Validación de almacenamiento.
- [ ] Validación de temperatura.
- [ ] Validación de estabilidad.
- [ ] Validación de Docker.
- [ ] Validación de Domus Server.
- [ ] Validación de Home Assistant.

## 6. Almacenamiento

### 6.1. Tarjeta microSD disponible

| Característica | Valor |
| --- | --- |
| Tipo | microSD |
| Capacidad nominal | 8 GB |
| Fabricante | Pendiente de identificar |
| Modelo | Pendiente de identificar |
| Clase de velocidad | Pendiente de identificar |
| Estado de conservación | Pendiente de validar |

### 6.2. Uso previsto

El almacenamiento deberá contener, según la configuración:

- Sistema operativo.
- Paquetes del sistema.
- Docker Engine.
- Imágenes Docker.
- Configuración de servicios.
- Base de datos SQLite.
- Datos de Home Assistant.
- Registros de aplicación.
- Archivos temporales.
- Datos históricos.

### 6.3. Limitaciones

Una tarjeta de 8 GB puede resultar insuficiente para
ejecutar todos los componentes previstos.

La capacidad nominal no representa el espacio disponible
tras instalar el sistema operativo.

No se garantizará la viabilidad del entorno de producción
hasta realizar las pruebas correspondientes.

### 6.4. Medidas de optimización

- Utilizar un sistema operativo ligero.
- Utilizar imágenes Docker optimizadas.
- Limitar el tamaño de los registros.
- Aplicar políticas de retención de datos.
- Evitar dependencias innecesarias.
- Evitar duplicar datos históricos.
- Eliminar imágenes Docker obsoletas de forma controlada.
- Monitorizar el espacio disponible.
- Almacenar copias de seguridad fuera de la microSD.
- Reducir escrituras innecesarias.

### 6.5. Ampliaciones posibles

| Alternativa | Finalidad |
| --- | --- |
| microSD de 32 GB | Ampliación básica |
| microSD de 64 GB | Mayor capacidad de almacenamiento |
| microSD High Endurance | Mayor resistencia a escrituras |
| SSD mediante USB | Mayor resistencia y capacidad |

El uso de SSD deberá tener en cuenta las limitaciones
de USB 2.0 y de alimentación de la Raspberry Pi.

No se realizará ninguna adquisición hasta comprobar
el estado y capacidad del almacenamiento actual.

## 7. Alimentación eléctrica

### 7.1. Fuente de alimentación disponible

Se dispone de una fuente de alimentación para la
Raspberry Pi.

Sus características exactas están pendientes de registrar.

### 7.2. Validaciones necesarias

- Tensión de salida.
- Intensidad máxima.
- Tipo de conector.
- Estado del cable.
- Estabilidad durante el funcionamiento.
- Ausencia de avisos de subtensión.

Una alimentación insuficiente puede provocar:

- Reinicios inesperados.
- Reducción del rendimiento.
- Fallos de dispositivos USB.
- Corrupción de datos.
- Inestabilidad de los servicios.

### 7.3. Ampliaciones futuras

Podrá evaluarse la incorporación de:

- Fuente de alimentación de mayor calidad.
- Sistema de alimentación ininterrumpida.
- Protección contra sobretensiones.

Estas ampliaciones no forman parte del presupuesto inicial.

## 8. Refrigeración y protección física

### 8.1. Refrigeración

Se comprobará la temperatura de la Raspberry Pi
durante diferentes condiciones de funcionamiento.

Podrán evaluarse:

- Disipadores pasivos.
- Carcasa ventilada.
- Ventilador.
- Refrigeración activa.

No se instalará refrigeración adicional hasta determinar
si resulta necesaria.

### 8.2. Ubicación física

El servidor deberá instalarse en una ubicación:

- Seca.
- Ventilada.
- Protegida del polvo excesivo.
- Alejada de fuentes de calor.
- Próxima a una conexión de red.
- Con alimentación eléctrica estable.
- Accesible para mantenimiento.
- Protegida frente a golpes y desconexiones accidentales.

## 9. Teléfono móvil

### 9.1. Dispositivo disponible

Se dispone de un iPhone con Expo Go instalado.

### 9.2. Finalidad

El teléfono permitirá:

- Ejecutar la aplicación durante el desarrollo.
- Validar la navegación.
- Validar el diseño de las pantallas.
- Comprobar la comunicación con el backend.
- Probar dispositivos simulados.
- Validar dispositivos reales.
- Comprobar el acceso local.
- Comprobar el acceso remoto.
- Validar notificaciones.
- Evaluar funcionalidades biométricas.

### 9.3. Limitaciones

Expo Go no representa necesariamente todas las
capacidades de una aplicación instalada de forma nativa.

Algunas funcionalidades podrán requerir:

- Development builds.
- Configuración nativa adicional.
- Compilaciones específicas.
- Certificados de distribución.
- Una cuenta de desarrollador de Apple.

La estrategia definitiva de distribución deberá evaluarse
antes de la primera versión estable.

## 10. Infraestructura de red

### 10.1. Elementos necesarios

- Router de la vivienda.
- Red local.
- Conexión Ethernet o WiFi.
- Acceso a Internet para las funcionalidades que lo requieran.
- Dispositivos autorizados.

### 10.2. Información pendiente

- Fabricante y modelo del router.
- Rango de direcciones IP.
- Cobertura WiFi.
- Disponibilidad de puertos Ethernet.
- Posibilidad de reservar direcciones mediante DHCP.
- Compatibilidad con redes independientes.
- Posibilidad de configurar una red IoT.

No se almacenarán contraseñas ni configuraciones
sensibles de red en el repositorio.

### 10.3. Configuración prevista

Se priorizará:

- Dirección estable para el servidor.
- Reserva DHCP cuando esté disponible.
- Acceso restringido a servicios internos.
- Separación de dispositivos IoT cuando resulte viable.
- Acceso remoto mediante Tailscale.
- Ausencia de redirecciones de puertos hacia Internet.

La configuración definitiva dependerá de las
características del router disponible.

## 11. Protocolos domóticos

### 11.1. WiFi

Permite conectar dispositivos directamente a la red local.

Ventajas:

- No requiere necesariamente un coordinador adicional.
- Amplia disponibilidad de dispositivos.
- Facilidad de incorporación inicial.
- Compatible con la infraestructura de red existente.

Limitaciones:

- Mayor consumo energético en determinados dispositivos.
- Posible saturación de la red inalámbrica.
- Dependencia de la cobertura.
- Posible dependencia de servicios externos.

Será uno de los protocolos prioritarios para las primeras
pruebas con dispositivos reales.

### 11.2. Zigbee

Protocolo inalámbrico de bajo consumo utilizado
habitualmente en dispositivos domóticos.

Ventajas:

- Bajo consumo energético.
- Adecuado para sensores alimentados mediante batería.
- Posibilidad de crear redes malladas.
- Amplia disponibilidad de dispositivos compatibles.
- Posibilidad de funcionamiento local.

Limitaciones:

- Requiere un coordinador compatible.
- Puede sufrir interferencias en la banda de 2,4 GHz.
- La compatibilidad depende de los dispositivos
  y de la integración utilizada.

La Raspberry Pi no dispone de coordinador Zigbee integrado.

### 11.3. Bluetooth Low Energy

Protocolo inalámbrico orientado a comunicaciones
de bajo consumo.

Ventajas:

- Bajo consumo energético.
- Adecuado para determinados sensores.
- Bluetooth integrado en la Raspberry Pi.

Limitaciones:

- Alcance limitado.
- Compatibilidad variable.
- Posible necesidad de proxies Bluetooth.

### 11.4. Z-Wave

Protocolo inalámbrico orientado a la automatización
doméstica.

Ventajas:

- Redes malladas.
- Bajo consumo.
- Interoperabilidad entre dispositivos compatibles.

Limitaciones:

- Requiere un controlador adicional.
- Coste potencialmente superior.
- Frecuencias dependientes de la región.

No será prioritario durante las primeras fases.

### 11.5. Matter

Estándar de interoperabilidad para dispositivos
inteligentes.

Puede utilizar diferentes tecnologías de red,
principalmente WiFi, Ethernet y Thread.

Su incorporación dependerá de:

- Compatibilidad de los dispositivos.
- Compatibilidad con Home Assistant.
- Recursos disponibles.
- Requisitos de controladores.
- Disponibilidad de un Thread Border Router cuando proceda.

### 11.6. Thread

Tecnología de red mallada basada en IPv6,
orientada a dispositivos de bajo consumo.

La Raspberry Pi no dispone de una radio Thread integrada.

Su utilización podrá requerir hardware adicional.

### 11.7. MQTT

Protocolo de mensajería utilizado habitualmente
en sistemas IoT.

No constituye por sí mismo una tecnología de radio.

Su utilización podrá requerir un broker MQTT,
como Eclipse Mosquitto.

No se incorporará un broker independiente hasta
que exista una necesidad concreta.

## 12. Comparativa de protocolos

| Protocolo | Hardware adicional | Prioridad inicial |
| --- | --- | --- |
| WiFi | No necesariamente | Alta |
| Ethernet | No necesariamente | Alta |
| Zigbee | Coordinador | Alta |
| Bluetooth LE | No necesariamente | Media |
| MQTT | Broker cuando proceda | Media |
| Matter | Depende del dispositivo | Baja |
| Thread | Radio y Border Router | Baja |
| Z-Wave | Controlador | Baja |

La selección definitiva dependerá de los dispositivos
adquiridos y de su compatibilidad real.

## 13. Dispositivos inteligentes previstos

### 13.1. Iluminación

- Bombillas inteligentes.
- Tiras LED.
- Interruptores inteligentes.
- Reguladores de intensidad.
- Controladores de iluminación.

Capacidades previstas:

- Encendido y apagado.
- Regulación de intensidad.
- Cambio de color.
- Temperatura de color.

### 13.2. Enchufes inteligentes

Capacidades previstas:

- Encendido y apagado.
- Consulta de estado.
- Medición de potencia.
- Medición de consumo energético.

La monitorización energética dependerá de las
capacidades específicas de cada modelo.

### 13.3. Sensores ambientales

- Sensores de temperatura.
- Sensores de humedad.
- Sensores de calidad del aire.
- Sensores de luminosidad.

Se priorizarán inicialmente los sensores de
temperatura y humedad.

### 13.4. Sensores de seguridad

- Sensores de apertura.
- Sensores de movimiento.
- Sensores de presencia.
- Sensores de fugas de agua.

Su incorporación se realizará progresivamente.

Los dispositivos de seguridad certificados no deberán
sustituirse por sistemas experimentales de Domus.

### 13.5. Climatización

- Termostatos inteligentes.
- Controladores de aire acondicionado.
- Válvulas termostáticas.
- Ventiladores compatibles.

Estas funcionalidades se reservarán principalmente
para ampliaciones posteriores.

### 13.6. Otros dispositivos

- Persianas.
- Cámaras.
- Sistemas de riego.
- Medidores eléctricos.
- Timbres inteligentes.
- Alimentadores para mascotas.

No se consideran necesarios para el desarrollo inicial.

## 14. Criterios de selección de dispositivos

Antes de adquirir un dispositivo se evaluará:

- Compatibilidad con Home Assistant.
- Compatibilidad con el protocolo seleccionado.
- Disponibilidad de control local.
- Dependencia de servicios en la nube.
- Necesidad de suscripciones.
- Precio.
- Consumo energético.
- Seguridad eléctrica.
- Certificaciones y conformidad aplicables.
- Disponibilidad de actualizaciones.
- Calidad del fabricante.
- Fiabilidad de la integración.
- Capacidades disponibles.
- Posibilidad de sustitución.
- Facilidad de instalación.
- Disponibilidad de documentación.

La compatibilidad deberá comprobarse para el modelo
exacto y no únicamente para la marca.

## 15. Seguridad eléctrica

Domus no sustituirá los mecanismos físicos de protección
de las instalaciones eléctricas.

Los dispositivos deberán utilizarse respetando:

- Tensión nominal.
- Intensidad máxima.
- Potencia máxima.
- Tipo de carga admitida.
- Condiciones ambientales.
- Instrucciones del fabricante.

No se utilizarán enchufes inteligentes para controlar
cargas que superen sus especificaciones.

Se prestará especial atención a:

- Calefactores.
- Radiadores eléctricos.
- Termos eléctricos.
- Aires acondicionados.
- Motores.
- Electrodomésticos de alta potencia.

Las modificaciones de instalaciones eléctricas fijas
deberán realizarse por personal cualificado.

Las automatizaciones no deberán anular protecciones
térmicas, eléctricas o mecánicas.

## 16. Dispositivos simulados

Durante las primeras fases se utilizarán dispositivos
virtuales que representen el comportamiento del hardware.

| ID | Dispositivo | Capacidades |
| --- | --- | --- |
| SIM-001 | Bombilla | Encendido y apagado |
| SIM-002 | Bombilla regulable | Encendido e intensidad |
| SIM-003 | Bombilla RGB | Encendido, intensidad y color |
| SIM-004 | Enchufe | Encendido y apagado |
| SIM-005 | Enchufe con medidor | Control y consumo |
| SIM-006 | Sensor de temperatura | Temperatura |
| SIM-007 | Sensor de humedad | Humedad |
| SIM-008 | Sensor ambiental | Temperatura y humedad |
| SIM-009 | Medidor energético | Potencia y energía |

El simulador permitirá representar:

- Estados normales.
- Cambios de estado.
- Mediciones variables.
- Dispositivos desconectados.
- Errores de comunicación.
- Retrasos de respuesta.
- Recuperación de conexiones.

Los dispositivos simulados no requerirán adquisiciones.

## 17. Plan de ampliación de hardware

### 17.1. Etapa 0 - Desarrollo sin inversión

Hardware utilizado:

- Ordenador actual.
- iPhone.
- Raspberry Pi disponible, cuando proceda.
- Tarjeta microSD disponible.
- Fuente de alimentación disponible.

Presupuesto adicional: 0 euros.

### 17.2. Etapa 1 - Validación del servidor

Posibles adquisiciones:

- Tarjeta microSD de mayor capacidad.
- Fuente de alimentación compatible.
- Cable Ethernet.
- Carcasa.
- Disipadores.

Solo se adquirirán los componentes que resulten
necesarios tras las validaciones.

### 17.3. Etapa 2 - Primer dispositivo real

Se propone comenzar con un enchufe inteligente WiFi
compatible con Home Assistant y con medición energética.

Permitirá validar:

- Descubrimiento.
- Encendido y apagado.
- Consulta de estado.
- Sincronización de eventos.
- Medición de potencia.
- Medición de energía.
- Históricos.
- Automatizaciones.
- Estimación de costes.

La selección del modelo se realizará cuando se alcance
la fase de integración real.

### 17.4. Etapa 3 - Monitorización ambiental

Posibles adquisiciones:

- Sensor de temperatura.
- Sensor de humedad.
- Sensor ambiental combinado.

Se priorizarán dispositivos con funcionamiento local.

### 17.5. Etapa 4 - Red Zigbee

Posibles adquisiciones:

- Coordinador Zigbee USB.
- Cable de extensión USB.
- Sensores Zigbee.
- Bombillas Zigbee.
- Enchufes Zigbee.

Se evaluará la compatibilidad con ZHA o Zigbee2MQTT.

La selección dependerá de las necesidades reales
y de los recursos disponibles.

### 17.6. Etapa 5 - Ampliación del servidor

Si la Raspberry Pi 3 Model B resulta insuficiente,
se evaluarán alternativas como:

- Raspberry Pi 4.
- Raspberry Pi 5.
- Mini PC de bajo consumo.
- Ordenador reutilizado.
- Distribución de servicios entre varios equipos.

La decisión se basará en:

- Rendimiento.
- Memoria RAM.
- Almacenamiento.
- Consumo eléctrico.
- Coste de adquisición.
- Coste de mantenimiento.
- Compatibilidad.
- Posibilidades de ampliación.

## 18. Presupuesto orientativo

Los siguientes importes son estimaciones iniciales
de planificación y no precios de compra verificados.

| Componente | Coste estimado | Prioridad |
| --- | --- | --- |
| microSD de 32 o 64 GB | 8-20 EUR | Condicional |
| microSD High Endurance | 12-30 EUR | Condicional |
| Fuente de alimentación | 8-15 EUR | Condicional |
| Cable Ethernet | 3-10 EUR | Condicional |
| Carcasa y refrigeración | 5-20 EUR | Condicional |
| Enchufe WiFi con medición | 10-25 EUR | Primera integración |
| Sensor de temperatura y humedad | 10-25 EUR | Media |
| Bombilla inteligente | 8-25 EUR | Media |
| Coordinador Zigbee | 20-45 EUR | Futura |
| Cable de extensión USB | 3-10 EUR | Futura |
| SSD y adaptador USB | 30-70 EUR | Futura |
| Sistema de alimentación ininterrumpida | 30-100 EUR | Opcional |

Los precios deberán actualizarse antes de realizar
cualquier adquisición.

No existe ninguna compra obligatoria durante
las primeras fases de desarrollo.

## 19. Validación del servidor

### 19.1. Comprobaciones iniciales

Una vez preparado el sistema operativo:

```bash
uname -m
cat /etc/os-release
lscpu
free -h
df -h
lsblk
hostname -I
```

### 19.2. Temperatura y alimentación

Cuando las herramientas estén disponibles:

```bash
vcgencmd measure_temp
vcgencmd get_throttled
```

### 19.3. Consumo de recursos

```bash
top
free -h
uptime
```

Una vez instalado Docker:

```bash
sudo docker stats
sudo docker system df
```

### 19.4. Pruebas progresivas

- Sistema operativo sin servicios adicionales.
- Docker Engine sin contenedores activos.
- Domus Server.
- Domus Server con SQLite.
- Domus Server con carga simulada.
- Home Assistant de forma independiente.
- Domus Server y Home Assistant simultáneamente.
- Incorporación de Tailscale.
- Funcionamiento continuo.

Se registrarán los resultados de cada configuración.

## 20. Criterios iniciales de viabilidad

Se proponen los siguientes objetivos orientativos:

| Indicador | Objetivo inicial |
| --- | --- |
| Uso habitual de CPU | Inferior al 70 % |
| Memoria disponible | Superior al 20 % |
| Espacio libre | Superior al 20 % |
| Temperatura habitual | Inferior a 70 grados Celsius |
| Respuesta de API local | Inferior a 500 ms en operaciones simples |
| Reinicios inesperados | Ninguno durante las pruebas |
| Prueba de estabilidad inicial | 24 horas |
| Prueba de estabilidad previa a producción | 7 días |

Estos valores constituyen objetivos iniciales
y deberán revisarse mediante mediciones reales.

La evaluación de memoria tendrá en cuenta la memoria
disponible, la presión de memoria y el uso de intercambio.

La temperatura se evaluará junto con posibles avisos
de limitación térmica o de alimentación.

El porcentaje de almacenamiento libre deberá
complementarse con una reserva absoluta suficiente
para actualizaciones y operaciones de mantenimiento.

## 21. Consumo eléctrico

El servidor estará destinado a funcionar continuamente.

El consumo deberá medirse cuando se encuentre operativo.

La estimación energética se realizará mediante:

Consumo mensual (kWh) =
Potencia media (W) x 24 x 30 / 1000

Coste mensual =
Consumo mensual (kWh) x Precio del kWh

La potencia real dependerá de:

- Hardware utilizado.
- Carga del procesador.
- Dispositivos USB.
- Almacenamiento.
- Refrigeración.
- Eficiencia de la fuente de alimentación.

No se utilizará la potencia máxima de la fuente
como equivalente al consumo real del servidor.

## 22. Mantenimiento preventivo

Se establecerán procedimientos para:

- Comprobar el espacio disponible.
- Comprobar la temperatura.
- Comprobar la estabilidad eléctrica.
- Revisar registros de errores.
- Revisar el estado de los servicios.
- Actualizar el sistema operativo.
- Actualizar dependencias.
- Realizar copias de seguridad.
- Comprobar la restauración de datos.
- Revisar el estado del almacenamiento.
- Limpiar físicamente el equipo cuando proceda.

Las copias de seguridad deberán almacenarse fuera
del dispositivo principal.

## 23. Plantilla de inventario de dispositivos

Cada nuevo dispositivo podrá registrarse mediante
la siguiente información:

- Identificador de hardware:
- Nombre:
- Tipo:
- Fabricante:
- Modelo:
- Protocolo:
- Capacidades:
- Ubicación:
- Fuente de alimentación:
- Fecha de adquisición:
- Precio:
- Estado:
- Integración de Home Assistant:
- Compatibilidad con Domus:
- Versión de firmware:
- Observaciones:

No se almacenarán credenciales, claves de emparejamiento
ni otros datos sensibles en el inventario del repositorio.

## 24. Decisiones de hardware

| ID | Decisión |
| --- | --- |
| HD-001 | Aprovechar la Raspberry Pi disponible |
| HD-002 | Mantener el presupuesto inicial en 0 euros |
| HD-003 | Utilizar dispositivos simulados inicialmente |
| HD-004 | Priorizar dispositivos con control local |
| HD-005 | Priorizar Ethernet para el servidor |
| HD-006 | Evaluar Raspberry Pi OS Lite de 64 bits |
| HD-007 | Validar la microSD antes de sustituirla |
| HD-008 | Incorporar Zigbee cuando exista una necesidad |
| HD-009 | Evaluar el hardware antes de ampliarlo |
| HD-010 | Almacenar copias de seguridad externamente |

## 25. Validaciones pendientes

- Características completas del ordenador.
- Estado físico de la Raspberry Pi.
- Estado de la tarjeta microSD.
- Características de la fuente de alimentación.
- Disponibilidad de cable Ethernet.
- Características del router.
- Cobertura WiFi de la vivienda.
- Rendimiento de Domus Server.
- Rendimiento de Home Assistant.
- Rendimiento conjunto de los servicios.
- Capacidad de almacenamiento necesaria.
- Consumo eléctrico real.
- Temperatura de funcionamiento.
- Compatibilidad de dispositivos reales.
- Necesidad de ampliaciones.

## 26. Estado actual

El hardware disponible se considera suficiente para
comenzar el desarrollo mediante dispositivos simulados.

La viabilidad de la Raspberry Pi como servidor definitivo
todavía no está confirmada.

No se realizarán adquisiciones hasta que las necesidades
del proyecto estén justificadas mediante pruebas.
