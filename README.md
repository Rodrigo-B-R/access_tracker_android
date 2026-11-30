# Access Tracker — Sonrisas de Cristal

App Android (Kotlin + Jetpack Compose) para el control de asistencia del personal de las estancias: checar entrada y salida con GPS, horario, asistencias, avisos y, para responsables y dirección, gestión de personal.

> ✅ **La app ya está conectada a la API real** (`sonrisas_cristal_api`) a través de un **túnel HTTPS de Cloudflare**. Los datos y los usuarios ya están almacenados en la base de datos (PostgreSQL), así que el login, las checadas, los horarios, las asistencias y los avisos son reales. La app nunca habla con la base directamente: solo con la API.

## Requisitos

- Android Studio (versión reciente con soporte para AGP/Kotlin del proyecto)
- JDK 11 o superior (el Android Studio incluye uno)
- Dispositivo o emulador con **Android 11 (API 30) o superior**

## Cómo correr el proyecto

### Desde Android Studio
1. Clona el repositorio y ábrelo con **File > Open** seleccionando la carpeta `access_tracker`.
2. Espera a que termine la sincronización de Gradle.
3. Elige un emulador o conecta un dispositivo con depuración USB.
4. Presiona **Run ▶** (módulo `app`).

### Desde la terminal
```bash
# Windows
gradlew.bat installDebug

# macOS / Linux
./gradlew installDebug
```
Requiere un emulador iniciado o dispositivo conectado (`adb devices`).

## Conexión con la API

La URL de la API se define en `app/build.gradle.kts` (`BuildConfig.API_BASE_URL`) y se puede cambiar con la propiedad Gradle `apiBaseUrl`:

- **Release:** URL HTTPS del túnel de Cloudflare (`-PapiBaseUrl=https://...`). Release **exige HTTPS**.
- **Debug:** `http://10.0.2.2:8000` (emulador → PC) por defecto, o la que indique `apiBaseUrl` (por ejemplo la IP de la PC en el wifi para un teléfono físico, o también la URL del túnel). El HTTP en claro solo se permite en debug.

## Login y usuarios

El login **valida usuario y contraseña contra la API** (`POST /login`) y el **perfil** lo determina el rol que devuelve el servidor:

| Rol de la API | Perfil en la app |
|---|---|
| `employee` | Empleada/o |
| `manager` | Responsable |
| `director` | Dirección |

Los usuarios ya están almacenados en la base de datos. Cuentas de ejemplo del seed (contraseña `Cristal2026`): `ana.torres` (empleada), `marisol.garcia` (responsable de Cumbres) y `direccion` (dirección). La sesión dura 60 minutos; después hay que volver a iniciar sesión.

Flujo tras iniciar sesión: **Permisos (ubicación y notificaciones) → pantalla principal del perfil**. El cambio de contraseña está disponible desde el menú de cuenta.

## Estructura

```
app/src/main/java/com/example/access_tracker/
├── components/    Componentes de UI reutilizables
├── data/          API, sesión (DataStore), cola offline y sincronización
│   └── local/         Room: tabla, DAO y base de datos
├── model/         Modelos de datos (DTOs de la API)
├── navigation/    NavHost y rutas
├── screens/
│   ├── comunes/       Login, contraseña, permisos, errores
│   ├── empleada/      Checar, asistencias, horario, avisos
│   ├── responsable/   Gestión de personal, horarios, avisos, bitácora
│   └── direccion/     Resumen, estadísticas, bitácora
└── ui/theme/      Colores, tipografía y tema
```

## Almacenamiento local

La app guarda datos en el teléfono con dos librerías de Jetpack:

| Qué | Dónde | Archivo |
|---|---|---|
| Sesión (token JWT, rol, usuario, expiración) | **DataStore** | `data/SessionStore.kt` |
| Última copia del estado del turno (para verlo sin internet) | **DataStore** | `data/CacheEstado.kt` |
| Checadas hechas sin internet, pendientes de enviar | **Room** (`access_tracker.db`, tabla `cola_checadas`) | `data/ColaChecadas.kt`, `data/local/` |

### Checadas sin conexión (Room)

- Si una entrada o salida **no se puede enviar** (sin internet), se guarda en Room con estado `PENDIENTE` y la hora real del toque. Si se envía bien a la primera, no se guarda nada.
- Cuando vuelve la conexión, `Sincronizador` las envía **en orden**, aunque la app esté cerrada (WorkManager), y cambia su estado:
  - `ENVIADA`: llegó al servidor; no se vuelve a mandar.
  - `RECHAZADA`: la API la rechazó (por ejemplo, sin turno); se avisa a la persona una sola vez.
- Las `ENVIADA` (y las `RECHAZADA` ya avisadas) se **borran solas a los 7 días**. Las `PENDIENTE` nunca se borran.
- Cada checada lleva el `usuarioId`: nunca se envía con la sesión de otra persona.

### Migración desde SharedPreferences

Las versiones anteriores usaban SharedPreferences. Al abrir la app por primera vez con esta versión, los datos se pasan solos (sesión y copia del turno a DataStore, cola a Room) y se borran los archivos viejos. Nadie pierde su sesión ni sus checadas pendientes.

### Ver los datos guardados

- **Room:** *View > Tool Windows > App Inspection > Database Inspector* → `access_tracker.db` → `cola_checadas`.
- **DataStore:** *Device Explorer* → `/data/data/com.example.access_tracker/files/datastore/`.

Para probar el modo sin conexión en el emulador, activa el **modo avión dentro del emulador** 

Estos archivos están excluidos de los respaldos de Android (`res/xml/backup_rules.xml` y `data_extraction_rules.xml`), porque contienen el token y ubicaciones.
