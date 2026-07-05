# Prompt de construcción — Dictador de Escritorio v1

## Contexto

Ya existe una extensión de Chrome funcional de dictado por voz ubicada en:

```
C:\Users\oaxac\Documents\programas\ExtencionesChrome\03072026-voice
```

Esa extensión usa:
- **Web Speech API** para reconocimiento de voz
- **LanguageTool** para corrección gramatical
- Arquitectura modular con namespace global `window.VD`

**El objetivo de este proyecto es llevar esa misma funcionalidad al escritorio de Windows** como una aplicación nativa que funcione en cualquier programa (Word, Notepad, VS Code, navegadores, etc.), no solo dentro de Chrome.

---

## Objetivo

Construir una **aplicación de escritorio para Windows** con Electron que permita al usuario:

1. Presionar un atajo de teclado global (`Ctrl+Shift+D` por defecto)
2. Hablar al micrófono
3. Recibir el texto reconocido, corregido ortográfica y gramaticalmente
4. Insertar ese texto automáticamente **donde esté el cursor**, en cualquier aplicación abierta

Todo sin modelos de lenguaje (LLM), sin APIs de IA, sin OpenAI, sin Gemini, sin Whisper API.

---

## Stack tecnológico obligatorio

| Tecnología | Versión mínima | Rol |
|-----------|---------------|-----|
| **Electron** | 30+ | Framework de escritorio (incluye Chromium → Web Speech API funciona) |
| **Node.js** | 20+ | Runtime |
| **Web Speech API** (`webkitSpeechRecognition`) | — | Reconocimiento de voz (built-in en Chromium) |
| **`@nut-tree/nut-js`** | última | Simular `Ctrl+V` a nivel de sistema operativo para insertar texto |
| **`electron-builder`** | última | Empaquetar como `.exe` instalable |
| **LanguageTool** | API pública o local | Corrección gramatical y ortográfica |
| **JavaScript ES2023** | — | Lenguaje principal |

**NO usar:**
- OpenAI API
- Whisper API
- Gemini
- Claude API
- Ollama
- Cualquier LLM
- TypeScript (JS puro con JSDoc para tipado)
- Frameworks de UI (React, Vue, Angular)

---

## Arquitectura de archivos

```
05072026-dictador-v1/
├── package.json
├── electron-builder.config.js
├── .eslintrc.json
├── .prettierrc
│
├── main/                          ← Proceso principal de Electron (Node.js)
│   ├── main.js                    ← Entry point, crea ventanas, gestiona ciclo de vida
│   ├── tray.js                    ← Ícono en la bandeja del sistema
│   ├── global-hotkey.js           ← Registro de atajos globales (electron.globalShortcut)
│   ├── injector.js                ← Inserta texto en el OS via clipboard + Ctrl+V simulado
│   └── ipc-handlers.js            ← Toda la comunicación IPC entre main y renderer
│
├── renderer/                      ← Proceso renderer (Chromium, tiene acceso a Web Speech API)
│   ├── overlay.html               ← Ventana flotante de dictado (siempre encima)
│   ├── overlay.js                 ← Lógica del overlay
│   ├── overlay.css                ← Estilos del overlay
│   ├── settings.html              ← Ventana de configuración
│   └── settings.js                ← Lógica de configuración
│
├── shared/                        ← Código compartido entre main y renderer
│   ├── constants.js               ← Constantes globales (eventos IPC, defaults)
│   └── settings-schema.js         ← Schema y valores por defecto de la configuración
│
├── speech/                        ← Motor de reconocimiento (corre en renderer)
│   ├── recognition-engine.js      ← Wrapper sobre Web Speech API
│   └── audio-meter.js             ← Nivel del micrófono via Web Audio API
│
├── language/
│   └── languagetool-client.js     ← Cliente HTTP para LanguageTool
│
├── assets/
│   ├── icon.ico                   ← Ícono de la app (Windows)
│   ├── icon.png                   ← Ícono PNG 256x256
│   └── sounds/
│       └── (generados en código con Web Audio API, no archivos)
│
└── tests/
    ├── run-tests.js               ← Test runner sin dependencias externas
    ├── languagetool.test.js
    ├── injector.test.js
    └── recognition.test.js
```

---

## Flujo completo de uso

```
1. App arranca → ícono aparece en la bandeja del sistema (system tray)
2. Usuario presiona Ctrl+Shift+D (hotkey global, funciona en cualquier app)
3. Ventana overlay flotante aparece encima de todo (always-on-top)
4. Overlay muestra: 🎤 Escuchando... + barra de nivel de audio + timer
5. Usuario habla
6. Resultados parciales se muestran en tiempo real en el overlay
7. Al terminar (silencio de 3 s, hotkey de nuevo, o tiempo máximo):
   a. Texto pasa por LanguageTool (si está habilitado)
   b. Texto corregido se copia al clipboard
   c. Se simula Ctrl+V → texto aparece donde estaba el cursor del usuario
8. Overlay muestra "✓ Insertado" y se oculta después de 1.5 s
```

---

## Especificaciones de cada módulo

### `main/main.js`
- Entry point de Electron
- Crear `BrowserWindow` para el overlay (transparent, always-on-top, no frame, no taskbar)
- Crear `BrowserWindow` para settings (normal, se abre desde tray)
- Llamar a `tray.js`, `global-hotkey.js`, `ipc-handlers.js` al arrancar
- Manejar el ciclo de vida: `app.on('ready')`, `app.on('window-all-closed')`, etc.
- La app NO se cierra al cerrar la ventana de settings — solo se minimiza a la bandeja
- Arrancar con Windows si el usuario lo configura (`app.setLoginItemSettings`)

### `main/tray.js`
- Ícono en la bandeja del sistema Windows
- Menú contextual al hacer clic derecho:
  - "Iniciar / Detener dictado"
  - "Configuración"
  - "Historial"
  - Separador
  - "Salir"
- Tooltip que muestra el estado actual ("Listo", "Escuchando...", "Procesando...")
- Ícono cambia de color según el estado

### `main/global-hotkey.js`
- Registrar `Ctrl+Shift+D` como hotkey global del OS usando `electron.globalShortcut`
- El hotkey funciona aunque la app esté en segundo plano
- Configurable: leer el hotkey guardado en settings antes de registrarlo
- Al cambiar el hotkey en settings: desregistrar el anterior, registrar el nuevo
- Exponer funciones: `register(hotkey, callback)`, `unregister()`, `rebind(newHotkey)`

### `main/injector.js`
- Insertar texto en cualquier aplicación del OS
- Estrategia principal:
  1. Guardar el contenido actual del clipboard
  2. Escribir el texto nuevo en el clipboard (`electron.clipboard.writeText`)
  3. Simular `Ctrl+V` con `@nut-tree/nut-js`
  4. Esperar 150 ms
  5. Restaurar el clipboard original
- Manejar el caso donde `@nut-tree/nut-js` no puede instalarse: fallback a solo copiar al clipboard y notificar al usuario
- Exportar: `async function injectText(text): Promise<boolean>`

### `main/ipc-handlers.js`
- Toda la comunicación entre el proceso main y los renderers
- Canales IPC a implementar:
  - `dictation:toggle` — iniciar o detener dictado
  - `dictation:stop` — detener explícitamente
  - `dictation:status` — consultar estado actual
  - `text:inject` — main recibe texto del renderer y lo inyecta en el OS
  - `settings:get` — renderer pide la configuración
  - `settings:save` — renderer guarda cambios
  - `settings:reset` — restablecer defaults
  - `history:get` — obtener historial
  - `history:add` — agregar entrada al historial
  - `history:clear` — limpiar historial
  - `overlay:show` — mostrar la ventana overlay
  - `overlay:hide` — ocultar la ventana overlay

### `renderer/overlay.html` + `overlay.js`
- Ventana pequeña, siempre encima (`always-on-top: true`)
- Sin bordes (`frame: false`), fondo transparente
- Tamaño aproximado: 300 × 140 px, posición: esquina inferior derecha
- Muestra:
  - Ícono de micrófono animado (pulsa cuando graba)
  - Estado: "Escuchando...", "Corrigiendo...", "✓ Insertado", errores
  - Barra de nivel de audio (0-100 de AudioMeter)
  - Temporizador de grabación (mm:ss)
  - Texto parcial reconocido en tiempo real
  - Contador de palabras y caracteres
- Botón de cerrar (X) que detiene el dictado si está activo
- Al terminar: se oculta automáticamente después de 1.5 s

### `renderer/settings.html` + `settings.js`
- Ventana de configuración completa
- Secciones: General, Dictado, Corrección, Interfaz, Historial, Exportar/Importar
- Ajustes a configurar:
  - Idioma (`es-ES`, `en-US`, `fr-FR`, etc.)
  - Hotkey global (grabador de teclas interactivo)
  - Reinicio automático si el micro se corta
  - Tiempo máximo de escucha (segundos, 0 = ilimitado)
  - LanguageTool: activar/desactivar, URL del servidor
  - Botón para probar conexión con LanguageTool
  - Arrancar con Windows (sí/no)
  - Modo oscuro / claro
  - Color de acento del overlay
  - Sonidos al iniciar/detener (sí/no)
  - Copiar al portapapeles automáticamente (además de insertar)
  - Máximo de entradas en el historial
- Botones: Guardar, Restablecer defaults, Exportar JSON, Importar JSON

### `speech/recognition-engine.js`
- Wrapper sobre `webkitSpeechRecognition` (disponible en Electron/Chromium)
- Configuración: idioma, continuous, interimResults, autoRestart, maxListenTime
- Auto-restart cuando el navegador corta la sesión inesperadamente
- Detección de silencio: 3 s sin resultados → detener automáticamente
- Emitir eventos: `start`, `interim`, `result`, `stop`, `error`
- Estados: `idle`, `listening`, `stopping`
- Antes de iniciar: llamar a `getUserMedia` para verificar permiso de micrófono

### `speech/audio-meter.js`
- Medir nivel del micrófono en tiempo real usando `AudioContext` + `AnalyserNode`
- Devolver valores 0-100 via callback cada frame (`requestAnimationFrame`)
- Liberar todos los recursos al detener

### `language/languagetool-client.js`
- POST a `/v2/check` con el texto y el idioma
- URL configurable (local o remota)
- Si está deshabilitado o sin URL: devolver el texto sin cambios
- Aplicar correcciones de atrás hacia adelante para preservar los offsets
- Solo aplicar correcciones con exactamente una sugerencia (evitar ambigüedad)
- Cancelar solicitudes anteriores si llega una nueva (AbortController)

### `shared/constants.js`
- Nombres de todos los canales IPC como constantes
- Nombres de eventos internos
- Evitar strings sueltos en el código

### `shared/settings-schema.js`
- Objeto `DEFAULT_SETTINGS` con todos los valores por defecto
- Guardar con `electron-store` o con `electron.app.getPath('userData')` + `fs.writeFileSync`
- **No usar** `localStorage` ni `chrome.storage`

---

## Almacenamiento

Usar **`electron-store`** (npm) para persistir la configuración:

```js
const Store = require('electron-store');
const store = new Store({ defaults: DEFAULT_SETTINGS });
```

Alternativa sin dependencias: leer/escribir un archivo `settings.json` en `app.getPath('userData')` con `fs`.

El historial también se guarda en `electron-store` con un límite de `maxHistory` entradas.

---

## Ventana overlay — especificaciones técnicas

```js
// main.js
const overlayWindow = new BrowserWindow({
  width: 320,
  height: 150,
  transparent: true,
  frame: false,
  alwaysOnTop: true,
  skipTaskbar: true,         // No aparece en la barra de tareas
  focusable: false,          // No roba el foco de la app donde está el usuario
  webPreferences: {
    nodeIntegration: false,
    contextIsolation: true,
    preload: path.join(__dirname, 'preload.js'),
  },
});
overlayWindow.setIgnoreMouseEvents(false); // Permite clic en el botón cerrar
overlayWindow.hide();                      // Empieza oculta
```

> `focusable: false` es crítico — si la ventana toma el foco, el cursor del usuario se pierde y `Ctrl+V` pega en el overlay en vez de en la app destino.

---

## Inserción de texto — detalle técnico

```js
// main/injector.js
const { clipboard } = require('electron');
const { keyboard, Key } = require('@nut-tree/nut-js');

async function injectText(text) {
  const previous = clipboard.readText();

  clipboard.writeText(text);

  // Pequeña espera para que el clipboard se actualice en el OS
  await new Promise(r => setTimeout(r, 80));

  await keyboard.pressKey(Key.LeftControl, Key.V);
  await keyboard.releaseKey(Key.LeftControl, Key.V);

  // Restaurar clipboard después de que el paste ocurrió
  await new Promise(r => setTimeout(r, 200));
  clipboard.writeText(previous);

  return true;
}
```

---

## Comunicación IPC — ejemplo de flujo

```
Renderer (overlay.js)          Main (ipc-handlers.js)         OS
        │                              │                        │
        │── ipcRenderer.invoke ────────▶                        │
        │   'text:inject', texto       │                        │
        │                              │── injector.js ────────▶│
        │                              │   clipboard + Ctrl+V   │
        │                              │◀── ok ─────────────────│
        │◀── { ok: true } ────────────│                        │
```

Usar siempre `ipcRenderer.invoke` / `ipcMain.handle` (no `send`/`on`) para comunicación con respuesta.

---

## Preload script

Crear `main/preload.js` que exponga solo las APIs necesarias al renderer:

```js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('electronAPI', {
  toggleDictation:  ()       => ipcRenderer.invoke('dictation:toggle'),
  stopDictation:    ()       => ipcRenderer.invoke('dictation:stop'),
  injectText:       (text)   => ipcRenderer.invoke('text:inject', text),
  getSettings:      ()       => ipcRenderer.invoke('settings:get'),
  saveSettings:     (data)   => ipcRenderer.invoke('settings:save', data),
  resetSettings:    ()       => ipcRenderer.invoke('settings:reset'),
  getHistory:       ()       => ipcRenderer.invoke('history:get'),
  addToHistory:     (entry)  => ipcRenderer.invoke('history:add', entry),
  clearHistory:     ()       => ipcRenderer.invoke('history:clear'),
  onOverlayCommand: (cb)     => ipcRenderer.on('overlay:command', (_, data) => cb(data)),
});
```

---

## package.json — estructura base

```json
{
  "name": "dictador-escritorio",
  "version": "1.0.0",
  "description": "Dictado por voz global para Windows",
  "main": "main/main.js",
  "scripts": {
    "start":   "electron .",
    "build":   "electron-builder",
    "test":    "node tests/run-tests.js"
  },
  "dependencies": {
    "@nut-tree/nut-js": "^4.0.0",
    "electron-store":   "^8.0.0"
  },
  "devDependencies": {
    "electron":         "^30.0.0",
    "electron-builder": "^24.0.0"
  }
}
```

---

## Extras deseables (si el tiempo lo permite)

- [ ] Historial de dictados con búsqueda
- [ ] Deshacer última inserción (`Ctrl+Z` vía `@nut-tree/nut-js`)
- [ ] Modo silencioso (sin sonidos)
- [ ] Múltiples idiomas configurables con cambio rápido desde el tray
- [ ] Estadísticas: palabras dictadas hoy, tiempo total
- [ ] Actualización automática con `electron-updater`
- [ ] Installer NSIS con `electron-builder` que instala en `Program Files`
- [ ] Inicio automático con Windows (opción en settings)

---

## Calidad de código requerida

- **JSDoc** en todas las funciones públicas
- **Manejo de errores** en todos los puntos críticos (permisos de micro, nut-js, LanguageTool)
- **Sin fugas de memoria**: liberar listeners, cerrar AudioContext, cancelar timers
- **Sin `var`**: usar `const` y `let`
- **Logs opcionales**: un módulo Logger con niveles, activable desde settings
- **Tests unitarios** para: languagetool client, injector logic, recognition config
- **Test runner propio** sin dependencias npm (igual al de la extensión Chrome)

---

## Referencia de código reutilizable

Los siguientes módulos de la extensión Chrome pueden copiarse con cambios mínimos:

| Archivo en la extensión | Equivalente en esta app |
|------------------------|------------------------|
| `utils/logger.js` | `shared/logger.js` (quitar el namespace `window.VD`) |
| `language/languagetool.js` | `language/languagetool-client.js` (sin cambios) |
| `speech/recognition.js` | `speech/recognition-engine.js` (sin cambios) |
| `speech/audio-meter.js` | `speech/audio-meter.js` (sin cambios) |
| `ui/overlay.js` (CSS/HTML) | `renderer/overlay.html` + `overlay.css` |
| `tests/languagetool.test.js` | `tests/languagetool.test.js` (sin cambios) |

---

## Instrucciones de entrega

1. Generar el proyecto **completo y funcional** — sin ejemplos incompletos
2. Todos los archivos listos para abrir en VS Code y ejecutar con `npm start`
3. Incluir instrucciones en un `README.md` para:
   - Instalar dependencias (`npm install`)
   - Ejecutar en modo desarrollo (`npm start`)
   - Generar el instalador `.exe` (`npm run build`)
   - Configurar LanguageTool local con Docker
4. Si el proyecto es muy grande, dividir en fases:
   - **Fase 1**: app funcional (hotkey → dictado → inserción), sin corrección
   - **Fase 2**: LanguageTool + settings completos
   - **Fase 3**: historial, extras, build final
5. Explicar brevemente cada archivo antes de generarlo
