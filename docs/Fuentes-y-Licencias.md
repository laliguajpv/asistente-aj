# AJ · Fuentes y licencias

[Dependencias, atribuciones y licencias](../THIRD_PARTY_LICENSES.md)

## 1. Resumen del Proyecto

- **Nombre:** AJ — Asistente Inteligente de Escritorio y Móvil
- **Ecosistema / Marca:** FortYours OS · AJVALENZ (`https://www.ajvalenz.cl`)
- **Base arquitectónica inicial:** [omarzamurai/dino](https://github.com/omarzamurai/dino)
- **Componentes principales:**
  - `windows/backend/`: API y núcleo en Python (`FastAPI`, `pywebview`, `google-genai`, `vosk`, `onnxruntime`, `cryptography`, etc.).
  - `windows/frontend/`: Interfaz True Liquid Glass y mascota 3D en `React`, `Three.js`, `Framer Motion` y `Vite`.
  - `android/`: Cliente nativo Kotlin + Jetpack Compose (`AJ-2.0.0-beta.2-release.apk`).
  - `docs/`: Documentación técnica, informes gráficos y reportes para web.

---

## 2. Paquetes de la beta 2

[Descargas y notas de la versión](https://github.com/laliguajpv/asistente-aj/releases/tag/v2.0.0-beta.2) · [Huellas SHA-256](beta/SHA256SUMS.txt) · [Versión de los componentes](../VERSION.json)

Windows se distribuye como ZIP portátil. La compilación usa Python, PyInstaller y el frontend construido con Vite. La APK nativa utiliza Kotlin, Jetpack Compose y Gradle Wrapper. Las dependencias de ejecución y sus versiones se detallan en el inventario de terceros.

## 3. Fuentes oficiales de referencia técnica

- **Pydantic:** https://github.com/pydantic/pydantic

- **Google GenAI Python SDK:** https://github.com/googleapis/python-genai
- **FastAPI:** https://github.com/fastapi/fastapi
- **pywebview:** https://pywebview.flowrl.com/
- **Vosk Offline Speech Recognition:** https://github.com/alphacep/vosk-api
- **Three.js:** https://threejs.org/
- **React:** https://react.dev/
- **Jetpack Compose & AndroidX:** https://developer.android.com/jetpack/compose
- **Tailscale:** https://tailscale.com/
- **RustDesk:** https://rustdesk.com/
