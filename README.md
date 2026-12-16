# AJ · Asistente inteligente de AJVALENZ

[Visitar la página oficial](https://ajvalenz.cl/aj/) · [Notas de la beta](https://github.com/laliguajpv/asistente-aj/releases/tag/v2.0.0-beta.1) · [Funciones y ediciones](docs/Informe-Capacidades-AJ-Web.md)

## Probar AJ Personal · Beta 2.0

| Plataforma | Descarga | Primer uso |
| --- | --- | --- |
| Windows 10/11 x64 | [ZIP portátil · 128,3 MB](https://github.com/laliguajpv/asistente-aj/releases/download/v2.0.0-beta.1/AJ-Beta-Windows-x64.zip) | Extrae todo el ZIP y abre AJ.exe dentro de la carpeta. Conserva sus dependencias. |
| Android 8 o posterior | [APK nativa · 16,1 MB](https://github.com/laliguajpv/asistente-aj/releases/download/v2.0.0-beta.1/AJ.apk) | Instala AJ.apk. En el PC activa Mis dispositivos y vincula el teléfono por QR o código. |

El ejecutable de Windows no tiene firma digital y muestra la versión interna 1.0.44. La APK 2.0.0-personal está firmada para depuración. Usa datos ficticios y copias de archivos durante las pruebas. Evita introducir contraseñas reales. El teléfono necesita acceso al PC para enviar órdenes.

[Descargar las huellas SHA-256](https://github.com/laliguajpv/asistente-aj/releases/download/v2.0.0-beta.1/SHA256SUMS.txt). Para comparar el archivo descargado en Windows usa Get-FileHash desde PowerShell.

La descarga pública corresponde a Personal. AJ Pro añade rutinas, informes, permisos por rol y auditoría. [Consultar a AJVALENZ](https://ajvalenz.cl/contacto.html).

## Reconocimiento de voz del dueño

En Windows, abre **Ajustes → Personal v2 → Reconocimiento de Voz del Dueño**. Pulsa **Registrar mi voz (3s)** y comprueba que aparezca **Bloqueo por voz: ACTIVO**. Si la voz no coincide con la huella local, AJ rechaza la activación por voz. Esta función no sustituye la confirmación de operaciones sensibles.

[Ver cómo configurar la voz](https://ajvalenz.cl/aj/#voz)

## Contenido del repositorio

El archivo index.html contiene la presentación, estilos e imágenes. Las láminas son conceptuales y el selector de autonomía es una simulación. Descarga los programas desde Releases. Los ZIP automáticos de GitHub contienen los archivos de este repositorio.

## Fuentes y licencias

AJ parte del proyecto [omarzamurai/dino](https://github.com/omarzamurai/dino). Consulta las [atribuciones y licencias de terceros](THIRD_PARTY_LICENSES.md) y las [referencias técnicas](docs/Fuentes-y-Licencias.md). La identidad visual y la mascota corresponden a AJVALENZ / FortYours OS.
