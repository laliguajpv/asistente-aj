# Dossier de Capacidades — Asistente Inteligente AJ (FortYours OS / AJVALENZ)

**Versión:** Beta 2.0 (Ediciones Personal y Pro)  
**Sitio web oficial:** `https://www.ajvalenz.cl`  
**Plataformas:** Windows 10/11 (x64) + Android (APK complementaria)

---

## 1. Propuesta de Valor para la Web
**AJ** es el copiloto inteligente oficial de **FortYours OS**: combina una mascota 3D interactiva con estética **True Liquid Glass**, control por voz natural con **biometría vocal del dueño**, bóveda cifrada de contraseñas local, organización reversible de archivos (**AJ Rewind**) y conexión privada con tu celular Android.

---

## 2. Características Destacadas

### A. Experiencia Visual y Escritorio 3D
- **Personaje 3D Oficial (PBR):** Cubo corporativo AJVALENZ con lentes científicos refractivos, brazos articulados con guantes blancos y saludo animado al iniciar.
- **Modo Flotante Arrastrable:** Vive directamente sobre el escritorio; se mueve con el mouse, muestra indicadores vivos (*Escuchando...*, *Pensando...*, *Trabajando...*, *Hablando...*) y abre el chat completo con 1 clic.
- **Interfaz True Liquid Glass:** Diseño claro corporativo (`#104B5E`, `#334155`, `#10B981`, `#00D4FF`) en Español, Inglés, Francés y Portugués.

### B. Voz Inteligente y Seguridad Biométrica
- **Activación por voz («AJ»):** Escucha local de bajo consumo con Vosk y transcripción multimodal de alta precisión.
- **Huella Vocal del Dueño:** Registra tu voz localmente (vector espectral en NumPy, sin guardar audio crudo) para bloquear activaciones de terceros.
- **Voz natural en 1 clic:** Botón rápido Verde (`ON`) / Rojo (`OFF`) y respuestas rápidas locales para consultas de disco y hora.

### C. Privacidad, Bóveda y Control Reversible
- **Dónde trabaja AJ (3 modos verificables):** `Solo este equipo` (bloquea salidas externas), `Mis dispositivos` (solo red privada) y `Nube opcional`.
- **Bóveda de Contraseñas Local:** Cifrado autenticado `AES-256-GCM` + `PBKDF2HMAC` + `DPAPI` de Windows, auto-bloqueo y revalidación explícita; nunca expuesta al modelo ni al chat.
- **AJ Rewind:** Propuesta determinista antes de mover archivos, diario transaccional y deshacer seguro verificando SHA-256 para conservar cambios ajenos.
- **Índice SQLite FTS5 («Recuerda esto»):** Memoria personal editable con procedencia, fecha UTC y olvido limpio.

### D. Conexión Móvil Android y Control Remoto
- **Emparejamiento en 1 toque:** Escáner QR nativo en la APK (`cl.ajvalenz.aj`), búsqueda automática en Wi-Fi y código rápido de 6 dígitos con almacenamiento en **Android Keystore**.
- **Sincronización en vivo:** Las órdenes enviadas desde el celular aparecen y se responden en el PC con voz y sin timeouts.
- **Acceso remoto:** Compatible con Tailscale (4G/5G), Wake-on-LAN y lanzador directo de RustDesk.

---

## 3. Comparativa de Ediciones

| Funcionalidad | AJ Personal (Beta) | AJ Pro |
| :--- | :---: | :---: |
| Mascota 3D flotante, Chat, Notas, Tareas y Temporizador | Incluido | Incluido |
| Voz bidireccional (ES/EN/FR/PT) + Biometría vocal del dueño | Incluido | Incluido |
| Bóveda local AES-256-GCM + DPAPI | Incluido | Incluido |
| AJ Rewind básico + Índice FTS5 | Incluido | Incluido |
| App Android + Portal Móvil QR + RustDesk / WoL | Incluido | Incluido |
| Rutinas declarativas multi-paso e informes | — | Incluido |
| RAG aislado por Organización y Proyecto | — | Incluido |
| Licenciamiento, Matriz RBAC y Auditoría exportable | — | Incluido |
