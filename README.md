# Domus

Sistema de gestión, monitorización y automatización inteligente del hogar.

## Descripción

Domus es un proyecto de domótica orientado a centralizar el control de los dispositivos inteligentes de una vivienda mediante una aplicación móvil y un servidor local basado en Raspberry Pi.

El proyecto nace con el objetivo de construir una solución modular, escalable, segura y personalizable, reduciendo la dependencia de plataformas externas y permitiendo incorporar nuevas funcionalidades de manera progresiva.

## Objetivos

- Centralizar el control de los dispositivos inteligentes.
- Gestionar las diferentes estancias de la vivienda.
- Monitorizar la temperatura y la humedad.
- Consultar el consumo energético.
- Crear escenas y automatizaciones.
- Permitir el acceso remoto seguro.
- Integrar dispositivos de diferentes fabricantes.
- Priorizar el funcionamiento local y la privacidad.
- Facilitar la incorporación de nuevas funcionalidades.

## Funcionalidades previstas

### Primera versión (v1.0.0)

- Autenticación de usuarios.
- Panel principal de la vivienda.
- Gestión de estancias.
- Gestión de dispositivos inteligentes.
- Control de iluminación y enchufes.
- Monitorización de temperatura y humedad.
- Monitorización del consumo eléctrico.
- Históricos y estadísticas.
- Escenas y automatizaciones básicas.
- Notificaciones y alertas.
- Integración con Home Assistant.
- Acceso local y remoto seguro.
- Personalización de la aplicación.

## Arquitectura

Domus estará compuesto por tres elementos principales:

- Aplicación móvil: interfaz de usuario para iOS y Android.
- Servidor local: gestión de datos, comunicaciones y lógica de negocio.
- Motor domótico: integración y comunicación con los dispositivos inteligentes.

La arquitectura permitirá que las automatizaciones funcionen independientemente de la aplicación móvil.

## Stack tecnológico

| Componente | Tecnología |
| --- | --- |
| Aplicación móvil | React Native |
| Framework móvil | Expo |
| Navegación | Expo Router |
| Lenguaje | TypeScript |
| Gestión de estado | Zustand |
| Backend | Node.js |
| Framework backend | Fastify |
| Base de datos | SQLite |
| API | REST |
| Comunicación en tiempo real | WebSockets |
| Motor domótico | Home Assistant |
| Contenedores | Docker Engine |
| Orquestación local | Docker Compose |
| Acceso remoto | Tailscale |
| Control de versiones | Git |
| Repositorio | GitHub |
| CI/CD | GitHub Actions |

## Hardware inicial

- Raspberry Pi 3 Model B.
- Tarjeta microSD de 8 GB.
- Fuente de alimentación.
- Conexión de red WiFi o Ethernet.
- Ordenador Windows con WSL 2 y Ubuntu.
- iPhone para pruebas de la aplicación móvil.

Durante las primeras fases se utilizarán dispositivos simulados para evitar inversiones iniciales en hardware adicional.

## Estructura prevista del proyecto

```text
domus/
├── apps/
│   ├── mobile/
│   └── server/
├── packages/
│   └── shared/
├── infrastructure/
├── scripts/
├── docs/
├── .github/
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── package.json
└── README.md
```

## Documentación

- [Requisitos](docs/REQUIREMENTS.md)
- [Arquitectura](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [Backlog](docs/BACKLOG.md)
- [Instalación](docs/INSTALLATION.md)
- [Hardware](docs/HARDWARE.md)
- [Seguridad](docs/SECURITY.md)
- [Metodología de desarrollo](CONTRIBUTING.md)
- [Historial de cambios](CHANGELOG.md)

## Metodología de desarrollo

El proyecto seguirá una metodología de desarrollo incremental basada en:

- Git Flow.
- Conventional Commits.
- Versionado semántico (SemVer).
- Desarrollo modular.
- Pruebas automatizadas.
- Integración y despliegue continuo.

## Estado del proyecto

Actualmente en fase inicial de preparación del entorno de desarrollo.

- Versión objetivo: 1.0.0.
- Fase actual: Sprint 0.
- Estado: En desarrollo.

## Autor

Guzmán Toribio Palomo.

## Licencia

Proyecto privado de uso personal. Licencia pendiente de definir.
