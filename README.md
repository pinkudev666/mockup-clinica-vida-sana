# Sistema de Gestión de Citas Médicas — Clínica Vida Sana (Mockup)

Prototipo visual e interactivo desarrollado para la **Evaluación 04 de Ingeniería de Software**, orientado a la gestión de reservas médicas, administración de agendas clínicas y monitoreo operativo multisucursal (**Sucursal Centro** y **Sucursal Avenida Alemania**).

## Descripción del Proyecto

La Clínica Vida Sana atiende cerca de 300 pacientes diarios en distintas especialidades y busca optimizar la asignación de horas médicas, disminuir la sobrecarga administrativa de las reservas telefónicas y presenciales, y disponer de estadísticas para la planificación de recursos. Este repositorio contiene el prototipo de interfaces web estructurado por roles de usuario.

## Características Principales del Prototipo

* **Arquitectura por Roles (6 Vistas):** Control de acceso simulado y portales diferenciados para *Paciente*, *Recepcionista*, *Médico*, *Personal Administrativo* y *Directivo*.
* **Diseño Adaptable (Responsive):** Interfaz optimizada mediante consultas `@media` en CSS para su correcta visualización en navegadores de escritorio, tablets y dispositivos móviles.
* **Flujos Interactivos con Datos Simulados:**
  * **Inicio de Sesión (`index.html`):** Validación de formato de RUT y acceso rápido por perfil de usuario.
  * **Portal Paciente (`paciente.html`):** Autogestión para solicitar, modificar y cancelar citas médicas en distintas sucursales.
  * **Portal Recepcionista (`recepcionista.html`):** Selección rápida de pacientes de prueba por RUT, búsqueda en atención presencial/telefónica, agendamiento en nombre del paciente y gestión de estados (*Por confirmar*, *Confirmada*, *Cancelada*) con confirmación mediante modal y opción *Deshacer*.
  * **Portal Médico (`medico.html`):** Visualización de agenda diaria, habilitación de turnos por sucursal, bloqueo de tramos horarios por procedimientos o contingencias (con detección de citas afectadas) y registro de asistencia (*Asistió* / *No asistió*).
  * **Portal Administrativo (`administrativo.html`):** Filtros operativos por fecha y sucursal, indicadores de gestión y generación de reportes estadísticos.
  * **Portal Directivo (`directivo.html`):** Panel resumen de estadísticas para planificación de recursos y registro de contingencias generales por sucursal.

## Estructura del Repositorio

```text
mockup-clinica-vida-sana/
├── index.html              # Inicio de sesión y selector rápido de roles
├── paciente.html           # Portal de autogestión del paciente
├── recepcionista.html      # Portal de atención en mesón y telefónica
├── medico.html             # Portal de agenda médica, bloqueos y asistencia
├── administrativo.html     # Portal de reportes y estadísticas operativas
├── directivo.html          # Portal ejecutivo y gestión de contingencias
├── css/
│   └── styles.css          # Hoja de estilos principal y reglas responsive
└── README.md               # Documentación del prototipo
```

## Datos de Prueba Incluidos

### Pacientes Registrados (Portal Recepcionista)
En `recepcionista.html` se incluyen tarjetas de selección rápida para autocompletar el campo de búsqueda y luego presionar **Buscar Paciente**:
* **`18456789-2`** — Juan Pablo Muñoz (1 reserva activa *Por confirmar*)
* **`16333444-5`** — María González (2 reservas activas: *Confirmada* y *Por confirmar*)
* **`17888999-0`** — Carlos Soto (Sin reservas activas)

### Agenda Médica de Prueba (Portal Médico)
En `medico.html` existen jornadas precargadas para el **Dr. Carlos Pérez (Cardiología)**:
* **`18/12/2026`:** Turno en *Sucursal Centro* (`09:00 - 13:00 hrs`) con 3 pacientes agendados.
* **`19/12/2026`:** Turno en *Sucursal Centro* (`10:00 - 17:00 hrs`) con 1 cita y 1 bloqueo de procedimiento clínico (`14:00 - 16:00 hrs`).

## Ejecución Local

El prototipo está construido exclusivamente con tecnologías web estándar (**HTML5**, **CSS3** y **JavaScript**), por lo que no requiere servidores backend ni instalación de dependencias:
1. Clonar o descargar este repositorio.
2. Abrir el archivo `index.html` directamente en cualquier navegador web compatible (Google Chrome, Microsoft Edge o Mozilla Firefox).

## Autora

* **Paula Contreras** — Ingeniería de Software, INACAP Temuco.