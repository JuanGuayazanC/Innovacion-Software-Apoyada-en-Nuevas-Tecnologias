# Innovación de Software Apoyada en Nuevas Tecnologías (SWNT)

Agrupa los laboratorios de desarrollo asistido por IA y el proyecto Festa.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Sobre la materia

**Innovación de Software Apoyada en Nuevas Tecnologías (SWNT)**  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios en Ingeniería de Software y Ciencias de la Computación  
Ingeniería de Sistemas · Escuela Colombiana de Ingeniería Julio Garavito

**Profesores:** DIEGO ALEJANDRO JARA ARANGO y RODRIGO HUMBERTO GUALTERO MARTÍNEZ  
**Mantenido por:** [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)

## Información académica

**Unidad académica:** Decanatura de Ingeniería de Sistemas (ISIS)  
**Centro de estudios:** Ingeniería de Software y Ciencias de la Computación  
**Programa:** Ingeniería de Sistemas  
**Universidad:** Escuela Colombiana de Ingeniería Julio Garavito  

## Estructura del proyecto

```
Innovacion-Software-Apoyada-en-Nuevas-Tecnologias/
├── Laboratorios/
│   ├── Microservicio-Huella-Carbono-SWNT/
│   ├── Optimizacion-SDLC-Predictive-Engine-SWNT/
│   ├── Primer-Vibe-EcoTrack-SWNT/
│   ├── Capstone-EcoTrack-AI-Vibe-Coding-SWNT/
│   ├── Estructura-Carpetas-EcoTech-SWNT/
│   ├── Spec-to-Code-EcoTrack-Dashboard-SWNT/
│   └── Proyecto-Final-EcoFlow-SWNT/
└── Proyectos/
    └── Festa/                                                 # Submódulos — organización Desparcha2-SWNT
        ├── Festa-Arquitectura/
        ├── festa-ai-service/
        ├── festa-analytics-service/
        ├── festa-user-service/
        ├── festa-auth-service/
        ├── festa-notification-service/
        ├── festa-payment-service/
        ├── festa-booking-service/
        ├── festa-event-service/
        ├── festa-mobile/
        ├── festa-gateway/
        └── festa-infra/
```

## Temas del curso

- IA generativa aplicada al desarrollo de software.
- Ingeniería de prompts para el ciclo de desarrollo de software (TDD, SOLID, refactorización).
- Vibe coding y prototipado con herramientas de IA (Cursor, Replit, Claude).
- Desarrollo guiado por especificaciones (SDD) con React, TypeScript, Vite y Supabase.
- Arquitectura de microservicios con IA, pagos y despliegue en la nube (proyecto Festa).

## Cosas a tener en cuenta

- Cada submódulo es un repositorio independiente con su propio historial y README.
- Los laboratorios corresponden al grupo SWNT-201 LAB de 2026-2. El proyecto Festa conserva sus repositorios en su organización.


## Herramientas

- **Cursor, Replit y Claude** — vibe coding y prototipado con IA.
- **TypeScript, JavaScript, React y Vite** — aplicaciones web de los laboratorios y de EcoFlow.
- **Next.js y Supabase** — MVP EcoTrack y backend de EcoFlow.
- **Express, Jest y Vitest** — servicios y pruebas de los laboratorios.
- **Flutter, Java, RabbitMQ, PostgreSQL/PostGIS, MongoDB y Redis** — plataforma de microservicios Festa.
- **Prometheus, Grafana, Terraform y Azure** — observabilidad e infraestructura de Festa.

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes (laboratorios y proyecto), organizados por carpetas. Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

- **Para consultar una actividad puntual**: entra directamente a su carpeta en GitHub (o navega el submódulo) y revisa su propio README.
- **Para tener todo el contenido en tu máquina**:

```bash
git clone --recurse-submodules https://github.com/JuanGuayazanC/Innovacion-Software-Apoyada-en-Nuevas-Tecnologias.git
```

Si ya clonaste el repositorio sin submódulos:

```bash
git submodule update --init --recursive
```
