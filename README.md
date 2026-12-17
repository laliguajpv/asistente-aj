# AJ · Asistente inteligente de AJVALENZ

[Visitar la página oficial](https://ajvalenz.cl/aj/) · [Notas de la beta](https://github.com/laliguajpv/asistente-aj/releases/tag/v2.0.0-beta.2) · [Funciones y ediciones](docs/Informe-Capacidades-AJ-Web.md)

## Probar AJ Personal · 2.0.0-beta.2

| Plataforma | Descarga | Primer uso |
| --- | --- | --- |
| Windows 10/11 x64 | [ZIP portátil · 128,3 MB](https://github.com/laliguajpv/asistente-aj/releases/download/v2.0.0-beta.2/AJ-2.0.0-beta.2-Windows-x64-candidata.zip) | Cierra AJ, respalda tus datos, extrae todo el ZIP en una carpeta nueva y abre AJ.exe desde ella. |
| Android 8 o posterior | [APK firmada · Beta 2 · 8,1 MB](https://github.com/laliguajpv/asistente-aj/releases/download/v2.0.0-beta.2/AJ-2.0.0-beta.2-release.apk) | Instala la APK firmada por AJVALENZ. La conexión al PC requiere HTTPS. |

**Windows** incorpora correcciones en el saludo hablado, la detección de silencio y la transcripción local con Vosk. El ejecutable portátil es una versión candidata sin firma digital.

**Android** conserva la APK firmada de la Beta 2. La vinculación con esta APK está pendiente de prueba física. Los enlaces HTTP pueden fallar. Usa datos ficticios y copias de archivos durante las pruebas. Evita introducir contraseñas reales. El teléfono necesita acceso al PC para enviar órdenes.

**Si instalaste la APK de depuración**, la firma cambió. Si Android rechaza la actualización, respalda y verifica tus datos antes de retirar la versión anterior. Después instala la nueva y vuelve a vincular el teléfono.

[Descargar las huellas SHA-256](https://github.com/laliguajpv/asistente-aj/releases/download/v2.0.0-beta.2/SHA256SUMS.txt). Para comparar el archivo descargado en Windows usa Get-FileHash desde PowerShell.

La descarga pública corresponde a Personal. AJ Pro añade rutinas, informes, permisos por rol y auditoría. [Consultar a AJVALENZ](https://ajvalenz.cl/contacto.html).

## Reconocimiento de voz del dueño

En Windows, abre **Ajustes → Personal v2 → Reconocimiento de Voz del Dueño**. Pulsa **Registrar mi voz (3s)** y comprueba que aparezca **Bloqueo por voz: ACTIVO**. Si la voz no coincide con la huella local, AJ rechaza la activación por voz. Esta función no sustituye la confirmación de operaciones sensibles.

[Ver cómo configurar la voz](https://ajvalenz.cl/aj/#voz)

## Contenido del repositorio

El archivo index.html contiene la presentación, estilos e imágenes. Las láminas son conceptuales y el selector de autonomía es una simulación. Descarga los programas desde Releases. Los ZIP automáticos de GitHub contienen los archivos de este repositorio.

## Fuentes y licencias

AJ parte del proyecto [omarzamurai/dino](https://github.com/omarzamurai/dino). Consulta las [atribuciones y licencias de terceros](THIRD_PARTY_LICENSES.md) y las [referencias técnicas](docs/Fuentes-y-Licencias.md). La identidad visual y la mascota corresponden a AJVALENZ / FortYours OS.
