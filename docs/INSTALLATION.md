# Guía de instalación de Domus

## 1. Introducción

Este documento describe los procedimientos de instalación,
configuración y ejecución de los diferentes componentes
del proyecto Domus.

La instalación se dividirá en tres entornos:

- DEV: desarrollo local.
- PRE: validación previa a producción.
- PRO: producción.

Actualmente se está preparando el entorno DEV.

## 2. Requisitos previos

### 2.1. Hardware de desarrollo

- Ordenador con Windows.
- Conexión a Internet.
- Teléfono móvil compatible con Expo Go.
- Espacio de almacenamiento suficiente para las dependencias.

### 2.2. Hardware de producción inicial

- Raspberry Pi 3 Model B.
- Tarjeta microSD de 8 GB.
- Fuente de alimentación compatible.
- Conexión a la red local.

El hardware de producción está pendiente de validación.

### 2.3. Software necesario

| Software | Finalidad |
| --- | --- |
| Windows | Sistema operativo anfitrión |
| WSL 2 | Entorno Linux sobre Windows |
| Ubuntu | Sistema operativo de desarrollo |
| Visual Studio Code | Editor de código |
| Git | Control de versiones |
| GitHub | Repositorio remoto |
| Node.js | Entorno de ejecución |
| npm | Gestión de dependencias |
| Docker Engine | Ejecución de contenedores |
| Docker Compose | Gestión de servicios |
| OpenSSH | Conexiones remotas |
| Expo Go | Pruebas de la aplicación móvil |

No se utilizará Docker Desktop.

## 3. Instalación del entorno Windows

### 3.1. Visual Studio Code

Descargar e instalar desde:

https://code.visualstudio.com/

Comprobar la instalación desde PowerShell:

```powershell
code --version
```

### 3.2. Git

Descargar e instalar desde:

https://git-scm.com/

Comprobar la instalación:

```powershell
git --version
```

Git para Windows será opcional para el desarrollo de Domus,
ya que el repositorio se gestionará desde Ubuntu.

### 3.3. OpenSSH

Comprobar la disponibilidad del cliente SSH:

```powershell
ssh -V
```

Si no está instalado, podrá habilitarse mediante las
características opcionales de Windows.

## 4. Instalación de WSL 2

Abrir PowerShell como administrador.

Instalar WSL:

```powershell
wsl --install
```

Actualizar WSL:

```powershell
wsl --update
```

Configurar WSL 2 como versión predeterminada:

```powershell
wsl --set-default-version 2
```

Consultar las distribuciones instaladas:

```powershell
wsl --list --verbose
```

Consultar la versión de WSL:

```powershell
wsl --version
```

Si Ubuntu no está instalado:

```powershell
wsl --install -d Ubuntu
```

Reiniciar Windows si el instalador lo solicita.

## 5. Configuración de Ubuntu

### 5.1. Primer inicio

Iniciar Ubuntu y configurar:

- Nombre de usuario.
- Contraseña del usuario.
- Configuración inicial del sistema.

### 5.2. Actualización del sistema

Ejecutar desde Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
```

### 5.3. Instalación de herramientas básicas

```bash
sudo apt install -y \
  git \
  curl \
  wget \
  ca-certificates \
  gnupg \
  unzip \
  build-essential \
  openssh-client
```

### 5.4. Comprobación del sistema

```bash
cat /etc/os-release
uname -m
git --version
curl --version
ssh -V
```

### 5.5. Ubicación de los proyectos

Los proyectos se almacenarán dentro del sistema de archivos
de Ubuntu.

Ubicación recomendada:

```text
~/proyectos/formacion/
```

Ubicación del proyecto Domus:

```text
~/proyectos/formacion/domus/
```

Crear el directorio si no existe:

```bash
mkdir -p ~/proyectos/formacion
```

Se evitará desarrollar directamente sobre rutas como:

```text
/mnt/c/
```

Esto permitirá mejorar el rendimiento de las operaciones
sobre archivos y reducir problemas de permisos.

## 6. Configuración de Visual Studio Code con WSL

Instalar la extensión oficial WSL desde Visual Studio Code
o desde PowerShell:

```powershell
code --install-extension ms-vscode-remote.remote-wsl
```

Acceder al directorio del proyecto desde Ubuntu:

```bash
cd ~/proyectos/formacion/domus
```

Abrir el proyecto:

```bash
code -n .
```

Visual Studio Code deberá mostrar en la esquina inferior
izquierda una conexión similar a:

```text
WSL: Ubuntu
```

La terminal integrada deberá ejecutar los comandos dentro
del entorno Linux.

Comprobar la ubicación de Git:

```bash
which git
```

Resultado esperado:

```text
/usr/bin/git
```

El repositorio no deberá gestionarse mediante Git para
Windows cuando se encuentre dentro del sistema de archivos
de Ubuntu.

## 7. Configuración de Git

### 7.1. Identidad

Configurar el nombre y correo electrónico del desarrollador:

```bash
git config --global user.name "Nombre del desarrollador"
git config --global user.email "correo@example.com"
```

Los valores deberán sustituirse por los correspondientes
al desarrollador.

Comprobar la configuración:

```bash
git config --global --list
```

### 7.2. Rama predeterminada

```bash
git config --global init.defaultBranch main
```

### 7.3. Autenticación con GitHub

La autenticación podrá realizarse mediante:

- HTTPS con un gestor de credenciales.
- Token de acceso personal.
- Claves SSH.

No se almacenarán tokens ni claves privadas en el repositorio.

### 7.4. Clonación del repositorio

```bash
cd ~/proyectos/formacion
git clone https://github.com/guzmantoribiopalomo-hash/domus.git
cd domus
```

Este comando se utilizará únicamente cuando el repositorio
todavía no exista en el equipo.

### 7.5. Configuración de ramas

Consultar las ramas disponibles:

```bash
git branch -a
```

Cambiar a la rama de desarrollo:

```bash
git switch develop
```

Actualizar la rama:

```bash
git pull --ff-only origin develop
```

Comprobar el estado del repositorio:

```bash
git status
```

Las convenciones de ramas y commits se encuentran
documentadas en CONTRIBUTING.md.

## 8. Instalación de Docker Engine

Docker Engine se instalará directamente dentro de Ubuntu.

No se utilizará Docker Desktop.

### 8.1. Documentación oficial

https://docs.docker.com/engine/install/ubuntu/

Se utilizará el repositorio oficial de Docker cuando
la versión de Ubuntu esté soportada.

La configuración exacta deberá adaptarse a la distribución
y versión del sistema operativo instalado.

### 8.2. Paquetes necesarios

Una vez configurado el repositorio oficial de Docker,
instalar los siguientes paquetes:

```bash
sudo apt update

sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

### 8.3. Configuración del servicio

Comprobar que systemd está disponible:

```bash
ps -p 1 -o comm=
```

Si systemd está habilitado:

```bash
sudo systemctl enable --now docker
```

Comprobar el estado:

```bash
sudo systemctl status docker
```

### 8.4. Comprobación de versiones

```bash
sudo docker version
sudo docker compose version
```

### 8.5. Validación de Docker

Ejecutar el contenedor de prueba:

```bash
sudo docker run --rm hello-world
```

Resultado esperado:

```text
Hello from Docker!
```

### 8.6. Permisos

Inicialmente se utilizará sudo para ejecutar Docker.

No se añadirá automáticamente el usuario al grupo docker,
ya que dicho grupo proporciona privilegios equivalentes
a los del administrador del sistema.

### 8.7. Comandos básicos

Consultar contenedores activos:

```bash
sudo docker ps
```

Consultar todos los contenedores:

```bash
sudo docker ps -a
```

Consultar imágenes:

```bash
sudo docker images
```

Consultar volúmenes:

```bash
sudo docker volume ls
```

Consultar el espacio utilizado:

```bash
sudo docker system df
```

## 9. Instalación de Node.js y npm

Estado: pendiente de validación dentro de Ubuntu.

La instalación de Node.js en Windows no garantiza
su disponibilidad dentro de WSL.

### 9.1. Comprobación inicial

Ejecutar desde Ubuntu:

```bash
node --version
npm --version
which node
which npm
```

### 9.2. Selección de versión

Se utilizará una versión LTS de Node.js compatible con:

- Expo.
- React Native.
- Fastify.
- SQLite.
- TypeScript.
- Arquitectura ARM64.

No se seleccionará automáticamente la versión más reciente.

Se priorizará la estabilidad y la compatibilidad entre
los componentes del proyecto.

### 9.3. Gestor de versiones

Se propone utilizar NVM para gestionar las versiones
de Node.js dentro de Ubuntu.

Documentación oficial:

https://github.com/nvm-sh/nvm

Una vez instalado NVM y seleccionada la versión adecuada:

```bash
nvm install --lts
nvm use --lts
```

La versión definitiva deberá validarse antes de configurar
el monorepositorio.

Posteriormente se registrará mediante un archivo .nvmrc
en la raíz del proyecto.

## 10. Instalación de dependencias de Domus

Estado: pendiente de DOMUS-0002.

Una vez configurado el monorepositorio, las dependencias
se instalarán desde la raíz del proyecto.

Para una instalación reproducible con package-lock.json:

```bash
npm ci
```

Para incorporar o actualizar dependencias:

```bash
npm install
```

Las dependencias deberán gestionarse mediante npm Workspaces.

No se instalarán dependencias globales innecesarias.

El archivo package-lock.json deberá mantenerse bajo
control de versiones.

## 11. Configuración de variables de entorno

Estado: pendiente de implementación.

Cada componente podrá disponer de sus propios archivos
de configuración.

Ejemplo de estructura:

```text
apps/server/.env.example
apps/server/.env
apps/mobile/.env.example
apps/mobile/.env
```

Los archivos .env.example contendrán únicamente valores
de ejemplo o configuraciones no sensibles.

Los archivos .env con credenciales reales no deberán
publicarse en el repositorio.

Las variables públicas de Expo no deberán contener
contraseñas, tokens privados ni otros secretos.

## 12. Aplicación móvil

Estado: pendiente de DOMUS-0003.

### 12.1. Instalación de Expo Go

Instalar Expo Go desde la App Store en el iPhone.

Documentación oficial:

https://expo.dev/go

La versión instalada deberá ser compatible con el SDK
de Expo utilizado en el proyecto.

### 12.2. Ejecución prevista

Una vez creada la aplicación móvil:

```bash
cd ~/proyectos/formacion/domus/apps/mobile
npx expo start
```

Expo mostrará un código QR para abrir la aplicación
desde el dispositivo móvil.

### 12.3. Conectividad

El ordenador y el iPhone deberán disponer de conectividad
entre sí.

Se comprobarán:

- Conexión a la misma red local.
- Dirección IP del ordenador.
- Configuración de red de WSL.
- Firewall de Windows.
- Disponibilidad del servidor Metro.
- Compatibilidad entre Expo Go y el SDK de Expo.

Si la conexión directa no funciona, podrá evaluarse
el modo túnel para el desarrollo:

```bash
npx expo start --tunnel
```

El modo túnel de Expo no se utilizará como mecanismo
de acceso remoto de producción.

La configuración definitiva de conectividad se documentará
una vez realizadas las primeras pruebas.

## 13. Backend

Estado: pendiente de DOMUS-0004.

El backend se desarrollará mediante Node.js, TypeScript
y Fastify.

Ubicación prevista:

```text
apps/server/
```

Puerto inicial previsto:

```text
3000
```

Endpoint de comprobación:

```text
GET /health
```

Una vez implementado el servidor, podrá comprobarse
su disponibilidad mediante:

```bash
curl http://localhost:3000/health
```

Los comandos definitivos de ejecución se documentarán
cuando se hayan configurado los scripts del proyecto.

## 14. Base de datos SQLite

Estado: pendiente de DOMUS-0005.

SQLite se ejecutará como parte del backend.

No será necesario instalar un servidor de base de datos
independiente.

Se deberá configurar:

- Librería de acceso.
- Ruta de almacenamiento.
- Sistema de migraciones.
- Permisos de acceso.
- Persistencia.
- Copias de seguridad.

Los archivos de base de datos no se publicarán en Git.

## 15. Simulador de dispositivos

Estado: pendiente de DOMUS-0006.

El simulador permitirá desarrollar y probar Domus sin
necesidad de adquirir dispositivos inteligentes.

Se ejecutará inicialmente como parte del backend.

La configuración deberá permitir diferenciar entre:

- Proveedor simulado.
- Proveedor Home Assistant.
- Otros proveedores futuros.

Los procedimientos de ejecución se incorporarán cuando
el simulador esté implementado.

## 16. Home Assistant

Estado: pendiente de integración.

Documentación oficial:

https://www.home-assistant.io/installation/

Se evaluará inicialmente Home Assistant Container
sobre Docker Engine.

La instalación definitiva dependerá de:

- Compatibilidad con el hardware.
- Arquitectura del sistema operativo.
- Memoria disponible.
- Almacenamiento disponible.
- Dispositivos que se quieran integrar.
- Requisitos de conectividad.

Puerto habitual:

```text
8123
```

No se expondrá Home Assistant directamente a Internet.

La configuración de producción no se realizará hasta
validar los recursos disponibles.

## 17. Preparación de la Raspberry Pi

Estado: pendiente.

### 17.1. Hardware disponible

- Raspberry Pi 3 Model B.
- 1 GB de memoria RAM.
- Tarjeta microSD de 8 GB.
- Fuente de alimentación.

### 17.2. Sistema operativo previsto

Se evaluará Raspberry Pi OS Lite de 64 bits.

Documentación oficial:

https://www.raspberrypi.com/software/

Se priorizará un sistema operativo sin entorno gráfico
para reducir el consumo de recursos.

### 17.3. Preparación prevista

- Descargar Raspberry Pi Imager.
- Seleccionar un sistema operativo compatible.
- Configurar el nombre del dispositivo.
- Configurar el usuario.
- Configurar la conexión de red.
- Habilitar SSH de forma segura.
- Preparar la tarjeta microSD.
- Iniciar la Raspberry Pi.
- Actualizar el sistema.
- Validar los recursos disponibles.

Antes de preparar la tarjeta microSD deberá comprobarse
si contiene información que deba conservarse.

La escritura de una nueva imagen eliminará su contenido.

### 17.4. Comprobaciones previstas

```bash
uname -m
cat /etc/os-release
free -h
df -h
lsblk
hostname -I
```

La instalación de Docker y Home Assistant estará
condicionada por los resultados de estas comprobaciones.

## 18. Acceso mediante SSH

Estado: pendiente de configuración de la Raspberry Pi.

La conexión inicial se realizará desde Ubuntu:

```bash
ssh usuario@direccion-ip
```

Los valores deberán sustituirse por los correspondientes
a la Raspberry Pi.

Se priorizará posteriormente la autenticación mediante
claves SSH.

No se habilitará el acceso SSH directo desde Internet.

## 19. Acceso remoto mediante Tailscale

Estado: pendiente.

Documentación oficial:

https://tailscale.com/kb/

Tailscale permitirá establecer conexiones privadas
entre dispositivos autorizados.

Se evaluará su instalación en:

- Raspberry Pi.
- iPhone.
- Ordenador de desarrollo, si resulta necesario.

No se configurará el acceso remoto de producción hasta
disponer de los mecanismos de autenticación y seguridad
correspondientes.

## 20. Entornos de ejecución

### 20.1. DEV

- Windows con WSL 2.
- Ubuntu.
- Visual Studio Code.
- Node.js.
- Expo Go.
- Backend local.
- SQLite de desarrollo.
- Dispositivos simulados.

### 20.2. PRE

- Configuración independiente.
- Datos de prueba.
- Pruebas de integración.
- Validación de migraciones.
- Validación de imágenes Docker.
- Validación de compatibilidad ARM64.

### 20.3. PRO

- Hardware de producción validado.
- Docker Engine.
- Docker Compose.
- Domus Server.
- Home Assistant.
- SQLite persistente.
- Tailscale.
- Dispositivos reales.
- Copias de seguridad.

Los entornos no deberán compartir credenciales ni bases
de datos reales.

## 21. Resolución de problemas

### 21.1. Git detecta permisos incorrectos

Si Git muestra un error similar a:

```text
fatal: detected dubious ownership
```

Comprobar que Visual Studio Code está conectado a WSL
y que Git se está ejecutando desde Ubuntu.

```bash
which git
pwd
```

No se deshabilitarán globalmente las comprobaciones
de seguridad de Git.

### 21.2. Docker no está disponible

Comprobar el estado del servicio:

```bash
sudo systemctl status docker
```

Iniciar el servicio si está detenido:

```bash
sudo systemctl start docker
```

Validar nuevamente:

```bash
sudo docker run --rm hello-world
```

### 21.3. Docker muestra un error de permisos

Utilizar sudo:

```bash
sudo docker ps
```

No modificar los permisos del socket de Docker para
permitir el acceso indiscriminado.

### 21.4. Node.js no está disponible

Comprobar la instalación dentro de Ubuntu:

```bash
which node
which npm
```

No utilizar automáticamente los ejecutables instalados
en Windows desde WSL.

### 21.5. Expo Go no conecta

Comprobar:

- Compatibilidad del SDK.
- Estado del servidor Metro.
- Conectividad de red.
- Configuración de WSL.
- Firewall de Windows.

Evaluar el modo túnel únicamente para desarrollo.

### 21.6. El servidor no responde

Comprobar los puertos en escucha:

```bash
ss -ltnp
```

Comprobar la respuesta local:

```bash
curl http://localhost:3000/health
```

Revisar los registros del servidor.

## 22. Versiones del entorno inicial

Versiones registradas durante la preparación del proyecto:

| Componente | Versión |
| --- | --- |
| WSL | 3.0.5.0 |
| Ubuntu | 26.04.1 LTS |
| Arquitectura de desarrollo | x86_64 |
| Git en Ubuntu | 2.53.0 |
| Git en Windows | 2.56.1 |
| Visual Studio Code | 1.149 |
| Docker Engine | 29.10.1 |
| Docker Compose | 5.8.1 |
| Node.js en Windows | 26.13.1 |
| npm en Windows | 12.2.2 |
| OpenSSH en Windows | 9.5p2 |
| Node.js en Ubuntu | Pendiente |
| npm en Ubuntu | Pendiente |
| Expo SDK | Pendiente |
| React Native | Pendiente |
| Fastify | Pendiente |
| SQLite | Pendiente |
| Home Assistant | Pendiente |
| Raspberry Pi OS | Pendiente |

Estas versiones representan el inventario inicial y no
constituyen versiones obligatorias para el proyecto.

Las versiones definitivas se establecerán mediante los
archivos de configuración y dependencias correspondientes.

## 23. Estado de instalación

| Componente | Estado |
| --- | --- |
| Windows | Configurado |
| WSL 2 | Configurado |
| Ubuntu | Configurado |
| Visual Studio Code | Configurado |
| Extensión WSL | Configurada |
| Git en Ubuntu | Configurado |
| Repositorio GitHub | Configurado |
| Ramas main y develop | Configuradas |
| Docker Engine | Configurado y validado |
| Docker Compose | Configurado |
| Expo Go | Instalado |
| Node.js en Ubuntu | Pendiente de validación |
| npm en Ubuntu | Pendiente de validación |
| Monorepositorio | Pendiente |
| Aplicación móvil | Pendiente |
| Backend | Pendiente |
| SQLite | Pendiente |
| Simulador | Pendiente |
| Home Assistant | Pendiente |
| Raspberry Pi | Pendiente |
| SSH hacia Raspberry Pi | Pendiente |
| Tailscale | Pendiente |
| Entorno PRE | Pendiente |
| Entorno PRO | Pendiente |

## 24. Mantenimiento de este documento

Esta guía deberá actualizarse cuando:

- Se incorporen nuevas dependencias.
- Se modifiquen los requisitos de instalación.
- Se actualicen las versiones principales.
- Se incorporen nuevos servicios.
- Se modifiquen los procedimientos de despliegue.
- Se identifiquen nuevos problemas de instalación.
- Se establezcan configuraciones definitivas.

Los procedimientos pendientes no deberán considerarse
validados hasta que se hayan ejecutado correctamente.
