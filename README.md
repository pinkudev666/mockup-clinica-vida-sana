# Clínica Vida Sana — Prototipo del Sistema de Gestión de Citas Médicas

Prototipo funcional web para la gestión integral de reservas, agendas médicas, contingencias operativas y reportes estadísticos de **Clínica Vida Sana**, diseñado bajo una interfaz unificada y adaptada a los cinco perfiles de usuario del sistema.

---

## 1. Estructura del Proyecto

```text
clinica-vida-sana/
├── index.html             # Pantalla de inicio de sesión y redirección por rol
├── paciente.html          # Portal Paciente: reserva, confirmación y cancelación de horas
├── recepcionista.html     # Portal Recepción: gestión presencial/telefónica por RUT
├── medico.html            # Portal Médico: agenda diaria, registro de asistencia y bloqueos
├── administrativo.html    # Portal Administrativo: generación de reportes y KPIs operativos
├── directivo.html         # Portal Directivo: consulta ejecutiva y contingencias generales
├── css/
│   └── styles.css         # Hoja de estilos global del sistema
└── README.md              # Documentación y guía de pruebas del prototipo
```

---

## 2. Cómo Ejecutar el Prototipo

No requiere instalación de dependencias ni servidor backend, ya que opera con datos simulados en memoria:

1. Clonar o descargar el repositorio en su equipo.
2. Abrir el archivo **`index.html`** directamente en cualquier navegador moderno (Chrome, Edge, Firefox) o mediante la extensión **Live Server** en Visual Studio Code.
3. Ingresar cualquiera de las credenciales de prueba detalladas a continuación (el campo RUT acepta formato con puntos o sin puntos).

---

## 3. Credenciales de Prueba y Accesos Rápidos

En la parte inferior de `index.html` se incluyen botones de **acceso rápido de demostración** que completan automáticamente el RUT y la contraseña de cada perfil (aislados conceptualmente como entorno de prueba). Si se prefiere el ingreso manual, las credenciales válidas son:

| Rol | Usuario | RUT | Contraseña | Vista Destino |
| :--- | :--- | :--- | :--- | :--- |
| **Paciente** | Juan Pablo Muñoz | `18.456.789-2` | `VidaSana2026` | `paciente.html` |
| **Recepcionista** | Camila Soto | `15.678.901-3` | `RecepCentro26!` | `recepcionista.html` |
| **Médico** | Dr. Carlos Pérez | `11.222.333-4` | `DrPerez.Cardio26` | `medico.html` |
| **Personal Administrativo** | Laura Torres | `14.999.888-7` | `AdminStats#26` | `administrativo.html` |
| **Directivo** | Roberto Díaz | `10.111.222-3` | `DirVidaSana*26` | `directivo.html` |

---

## 4. Guía de Pruebas y Datos Precargados por Portal

### Portal Paciente (`paciente.html`)
* **Desplegables encadenados:** Al cambiar la **Sucursal** (`Centro` o `Av. Alemania`), se actualizan dinámicamente las especialidades, los profesionales y los bloques horarios disponibles.
* **Ciclo de estado:** Las citas nuevas nacen en estado **`Por confirmar`**. Desde la tabla derecha se puede confirmar asistencia o cancelar la reserva mediante modal de confirmación.

### Portal Recepcionista (`recepcionista.html`)
Para probar la atención en mesón o telefónica, existen **3 pacientes precargados** en el buscador por RUT (formato sin puntos, ej. `18456789-2`):
* **`18456789-2` (Juan Pablo Muñoz):** Tiene 1 cita en estado `Por confirmar` en Cardiología (`Centro`, `19/12/2026` - `11:00 hrs`).
* **`16333444-5` (María González):** Tiene 2 citas activas (`Dermatología` en `Av. Alemania` y `Medicina General` en `Centro`).
* **`17888999-0` (Carlos Soto):** Paciente registrado sin reservas activas (permite verificar el mensaje de estado vacío y agendarle una hora nueva desde el formulario izquierdo).
* **Notificaciones con reversión:** Todas las acciones de agendar, confirmar o cancelar muestran un *toast* flotante con botón **Deshacer** durante 6 segundos.

### Portal Médico (`medico.html`)
* **Agenda por día:** Precargada con pacientes para el **`18/12/2026`** y **`19/12/2026`**.
* **Asistencia:** Permite marcar **`Asistió`** o **`No asistió`** (con confirmación modal para inasistencias).
* **Bloqueos por contingencia:** El campo de motivo/contingencia es obligatorio (muestra validación visual en rojo si está vacío). Si el tramo bloqueado coincide con citas agendadas (por ejemplo, el `18/12/2026` de `09:00` a `11:00`), despliega un modal detallando los pacientes afectados antes de anularlas, permitiendo revertir la acción desde el botón **Deshacer** del *toast*.

### Portal Personal Administrativo (`administrativo.html`)
Los indicadores superiores (KPIs) y la tabla desglosada se calculan al presionar **"Generar Estadísticas"**, reaccionando a la combinación de **Rango de Fechas + Sucursal + Especialidad**:
* **Noviembre 2026 (`01/11/2026` al `30/11/2026`):** Datos consolidados de las sucursales `Centro` y `Av. Alemania` (217 citas totales).
* **Diciembre 2026 (`01/12/2026` al `31/12/2026`):** Datos acumulados del mes en curso desglosados por médico (`Dr. Carlos Pérez`, `Dra. Sofía Herrera`, `Dra. Elena Rojas`, `Dra. Paula Fuentes`).
* **Semana Actual (`14/12/2026` al `20/12/2026`):** Subconjunto semanal para pruebas de rangos acotados.
* Cada reporte generado se añade automáticamente al listado de **Reportes Publicados (Directivos)**.

### Portal Directivo (`directivo.html`)
* **Consulta de Estadísticas Operativas:** Permite filtrar indicadores por período rápido o personalizado, sucursal y especialidad presionando **"Visualizar Reporte"**.
* **Contingencias Generales:**
  * Si la fecha de inicio y término corresponden al **mismo día**, se despliegan automáticamente los campos **Hora Inicio** y **Hora Término** para delimitar el tramo afectado.
  * Si abarca **varios días**, se registra como jornada completa.
  * Exige descripción obligatoria, solicita confirmación mediante modal y permite revertir la publicación desde el botón **Deshacer**.