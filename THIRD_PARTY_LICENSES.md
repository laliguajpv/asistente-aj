# Third-Party Licenses & Sources — AJ (FortYours OS / AJVALENZ)

Este documento reúne las fuentes, atribuciones y licencias de terceros utilizadas en **AJ** (`AJVALENZ / FortYours OS`) para su inclusión directa en el repositorio oficial de GitHub.

---

## 1. Proyecto Base y Propiedad de Marca

- **Base arquitectónica inicial:** Inspirado y adaptado a partir del repositorio base [omarzamurai/dino](https://github.com/omarzamurai/dino).
- **Identidad visual, mascota 3D y marca:** Propiedad de **AJVALENZ / FortYours OS** (`https://www.ajvalenz.cl`).

---

## 2. Backend Windows (`windows/backend`) — Python

Versiones y licencias verificadas directamente desde los metadatos instalados en el entorno virtual del proyecto (`windows/.venv`):

| Paquete | Versión verificada | Licencia | Fuente / Repositorio |
| :--- | :--- | :--- | :--- |
| `fastapi` | `0.168.0` | MIT | https://github.com/fastapi/fastapi |
| `uvicorn` | `0.56.0` | BSD-3-Clause | https://github.com/Kludex/uvicorn |
| `pydantic` | `2.14.4` | MIT | https://github.com/pydantic/pydantic |
| `google-genai` | `3.9.0` | Apache-2.0 | https://github.com/googleapis/python-genai |
| `python-multipart` | `0.0.34` | Apache-2.0 | https://github.com/Kludex/python-multipart |
| `pywebview` | `6.2.1` | BSD-3-Clause | https://pywebview.flowrl.com/ |
| `pythonnet` | `3.2.1` | MIT | https://pythonnet.github.io/ |
| `vosk` | `0.3.45` | Apache-2.0 (`OSI Approved :: Apache Software License`) | https://github.com/alphacep/vosk-api |
| `cryptography` | `51.0.1` | Apache-2.0 OR BSD-3-Clause | https://cryptography.io/ |
| `qrcode` | `8.2` | BSD | https://github.com/lincolnloop/python-qrcode |
| `numpy` | `2.4.6` | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | https://numpy.org |
| `pillow` | `13.0.0` | MIT-CMU | https://python-pillow.org/ |
| `pystray` | `0.19.5` | LGPLv3 | https://github.com/moses-palmer/pystray |
| `websockets` | `17.4` | BSD-3-Clause | https://github.com/python-websockets/websockets |
| `onnxruntime` | `1.32.0` | MIT | https://onnxruntime.ai |
| `pypdf` | `7.3.1` | BSD-3-Clause | https://github.com/py-pdf/pypdf |
| `soundcard` | `0.4.6` | BSD-3-Clause | https://github.com/bastibe/SoundCard |
| `ddgs` | `9.16.1` | MIT | https://github.com/deedy5/ddgs |

> **Nota sobre `pystray` (`LGPLv3`):** Si distribuyes binarios compilados, conserva la atribución y este archivo de licencias de terceros junto al paquete distribuible.

---

## 3. Frontend (`windows/frontend`) — React, Three.js y Vite

Versiones y licencias verificadas desde `windows/frontend/node_modules/*/package.json`:

| Paquete | Versión verificada | Licencia | Fuente / Sitio oficial |
| :--- | :--- | :--- | :--- |
| `react` | `19.3.1` | MIT | https://react.dev/ |
| `react-dom` | `19.3.1` | MIT | https://react.dev/ |
| `three` | `0.187.0` | MIT | https://threejs.org/ |
| `framer-motion` | `12.43.0` | MIT | https://www.framer.com/motion/ |
| `vite` | `7.3.7` | MIT | https://vite.dev |
| `@vitejs/plugin-react` | `5.2.0` | MIT | https://github.com/vitejs/vite-plugin-react |
| `typescript` | `5.9.3` | Apache-2.0 | https://www.typescriptlang.org/ |

---

## 4. Aplicación Android (`android/app/build.gradle.kts`)

Dependencias declaradas en el proyecto Android:

| Dependencia | Versión / BOM | Origen / Licencia habitual | Fuente |
| :--- | :--- | :--- | :--- |
| `androidx.core:core-ktx` | `1.13.1` | Apache-2.0 (AndroidX / AOSP) | https://developer.android.com/jetpack/androidx |
| `androidx.activity:activity-compose` | `1.9.2` | Apache-2.0 (AndroidX) | https://developer.android.com/jetpack/compose |
| `androidx.lifecycle:lifecycle-viewmodel-compose` | `2.8.6` | Apache-2.0 (AndroidX) | https://developer.android.com/topic/libraries/architecture/viewmodel |
| `androidx.compose:compose-bom` | `2024.09.03` | Apache-2.0 (AndroidX) | https://developer.android.com/jetpack/compose/bom |
| `androidx.security:security-crypto` | `1.1.0-alpha06` | Apache-2.0 (AndroidX) | https://developer.android.com/jetpack/androidx/releases/security |
| `org.jetbrains.kotlinx:kotlinx-coroutines-android` | `1.8.1` | Apache-2.0 (JetBrains) | https://github.com/Kotlin/kotlinx.coroutines |
| `com.google.android.gms:play-services-code-scanner` | `16.1.0` | Google APIs Terms / Android SDK | https://developers.google.com/ml-kit/vision/barcode-scanning/code-scanner |
| `org.json:json` | `20240303` | JSON License | https://github.com/stleary/JSON-java |
| `junit:junit` | `4.13.2` | EPL-1.0 (solo tests) | https://junit.org/junit4/ |

---

## 5. Ecosistema y Herramientas Externas Compatibles (Instalación Opcional del Usuario)

AJ se integra con herramientas externas instaladas por separado por el usuario (no redistribuidas dentro del código fuente):

- **Google Gemini API / Gemini Live:** https://ai.google.dev/
- **Tailscale (red privada mesh / acceso remoto):** https://tailscale.com/
- **RustDesk (escritorio remoto opcional):** https://rustdesk.com/ (AGPL-3.0 en su cliente/servidor oficial)
- **Modelos de reconocimiento de voz Vosk:** https://alphacephei.com/vosk/models (Apache-2.0)
