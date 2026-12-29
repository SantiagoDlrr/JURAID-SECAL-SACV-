<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/portada-oscuro.svg">
  <img src=".github/readme/portada-claro.svg" alt="JurAid" width="100%">
</picture>
</p>

App de Android para la Clínica Penal del Tec de Monterrey, que lleva los casos, las citas y la orientación legal al teléfono.

<p>
<picture>
  <source media="(max-width: 600px)" srcset=".github/readme/tecnologias-movil.svg">
  <img src=".github/readme/tecnologias.svg" alt="Kotlin, Jetpack Compose, Supabase, Firebase">
</picture>
</p>

![Lista de casos de un abogado y pantalla de inicio con artículos legales](.github/readme/captura.png)

## <img src=".github/readme/icono-balanza.svg" alt="" width="30" align="top"> Qué es

JurAid digitaliza el trabajo de la Clínica Penal, donde estudiantes y abogados dan asesoría legal. Quien necesita ayuda puede informarse y pedir una cita, y la clínica lleva sus casos en un solo lugar. La desarrollamos para la materia TC2007B del Tec de Monterrey.

## <img src=".github/readme/icono-expediente.svg" alt="" width="30" align="top"> Qué hace

La app muestra una pantalla de inicio distinta según quién entra:

| Clientes | Estudiantes | Abogados |
|---|---|---|
| Solicitan asesorías | Consultan sus casos asignados | Administran casos y citas |
| Siguen su caso | Revisan su horario | Coordinan a los estudiantes |
| Leen artículos legales | | Publican artículos |

También permite entrar con biometría y envía notificaciones.

## <img src=".github/readme/icono-capas.svg" alt="" width="30" align="top"> Cómo funciona

La interfaz está hecha con Jetpack Compose y cada sección tiene su propio ViewModel. Los datos y archivos viven en Supabase, y Firebase envía las notificaciones.

## <img src=".github/readme/icono-telefono.svg" alt="" width="30" align="top"> Cómo correrlo

Necesitas Android Studio y un dispositivo o emulador con Android 8.0 o superior.

```bash
git clone https://github.com/ErickinSegura/SECAL-SACV.git
```

Abre la carpeta `Proyecto/` en Android Studio y ejecuta el módulo `app`. La app depende de los proyectos de Supabase y Firebase del equipo; para usar los tuyos, cambia `Credentials.kt` y `google-services.json`.

## <img src=".github/readme/icono-equipo.svg" alt="" width="30" align="top"> Equipo

SECAL: [Santiago de la Riva Juárez](https://github.com/SantiagoDlrr), [Erick Segura Sánchez](https://github.com/ErickinSegura), [Christel Gómez Velázquez](https://github.com/Chrissstel), [Alvaro Eduardo Lozano Medina](https://github.com/AlvaroCheese) y [Emiliano Luna George](https://github.com/emilunageo).

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/pie-oscuro.svg">
  <img src=".github/readme/pie-claro.svg" alt="" width="100%">
</picture>
</p>
