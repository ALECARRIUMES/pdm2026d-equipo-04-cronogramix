# Cronogramix

Aplicación orientada a apoyar la gestión de torneos interfacultades de la Universidad Mesoamericana, Sede Quetzaltenango.

## Problema

Actualmente, la inscripción y validación de los equipos participantes en los torneos interfacultades se realiza mediante formularios físicos y revisiones administrativas manuales.

Coordinación de Deportes debe revisar la información de los equipos, comprobar la elegibilidad de los jugadores y verificar que se cumplan los requisitos de participación. Este proceso dificulta mantener la información centralizada y conocer oportunamente el estado de cada inscripción.

## Usuario principal

El usuario principal de Cronogramix es **Coordinación de Deportes de UMES**, responsable de administrar los torneos interfacultades, revisar las inscripciones y validar la participación de los equipos.

Como usuario secundario se contempla al **capitán de cada equipo**, quien será responsable de registrar el equipo y su nómina de jugadores.

## Objetivo del MVP

Digitalizar el flujo inicial de inscripción de equipos para que los capitanes puedan registrar su información y Coordinación de Deportes pueda revisar la elegibilidad de los participantes antes de aprobar, rechazar o solicitar correcciones a una inscripción.

## Flujo principal

**Capitán registra equipo → registra jugadores → Coordinación de Deportes revisa la inscripción y elegibilidad → inscripción aprobada, rechazada o pendiente de corrección.**

## Alcance del MVP

En esta primera etapa se incluye:

1. Registro de un equipo y su nómina de jugadores.
2. Registro y revisión del estado de elegibilidad de los jugadores.
3. Aprobación, rechazo o solicitud de corrección de una inscripción.

## Fuera del MVP actual

Por el momento no se incluye:

1. Generación automática de calendarios, round robin y fases eliminatorias.
2. Registro de resultados, goles, puntos, faltas y estadísticas deportivas.
3. Integración automática con sistemas institucionales de UMES.

Estas funciones forman parte de la evolución futura de Cronogramix.

## Visión futura

Cronogramix podrá evolucionar para administrar diferentes disciplinas deportivas como fútbol, básquetbol y voleibol, incorporando progresivamente:

- configuración de torneos;
- calendario de partidos;
- canchas y horarios;
- round robin;
- tablas de posiciones;
- fases eliminatorias;
- resultados;
- estadísticas deportivas;
- solicitudes de reprogramación;
- historial de torneos.

Las reglas particulares deberán adaptarse al deporte correspondiente.

## Equipo

| Rol                   | Integrante                       | GitHub           |
| --------------------- | -------------------------------- | ---------------- |
| Producto / PM         | Alejandro Carrillo García        | @ALECARRIUMES    |
| Arquitectura          | Wesley Rangeli Cardona Castillo  | @Casttle22       |
| UX / Investigación    | Alex Antony De León Gramajo      | @AlexDLG1        |
| QA                    | José Andrés Quijivix Juárez      | @Quiji           |
| Release / Integración | Pablo Ricardo Calderón Solórzano | @RicardoCalderon |

Los roles corresponden a la semana actual y pueden rotarse durante el desarrollo del proyecto.

## Flujo de trabajo

Todo cambio en el repositorio debe seguir el proceso:

`Issue → Rama → Pull Request → Revisión → Merge`

Nadie trabaja directamente sobre `main`.

Cada tarea debe contar con responsable, criterios de aceptación y evidencia verificable.

## Privacidad y datos

El repositorio es público, por lo que no deben almacenarse datos personales reales de estudiantes, como números de carné, DPI, fotografías, información académica u otros datos institucionales sensibles.

Para desarrollo y pruebas se utilizarán datos ficticios.

## Estado actual

El proyecto se encuentra en:

**M1 - Arquitectura y datos**

El objetivo de este milestone es definir el flujo principal del MVP, preparar la estructura inicial de Flutter, establecer la navegación base, definir los modelos principales y documentar la estrategia inicial de estado y datos.
