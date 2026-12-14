# DSH-Android — build con main 9dda8b0 (14 dic 2026)

APK arm64 compilado desde el código más reciente de
[jackwener/DSH-Android](https://github.com/jackwener/DSH-Android) (`main` @ `9dda8b0`, 14 dic 2026),
que incluye los **70 commits posteriores** al release oficial `v0.3.11` (6 nov 2026).

## Descargar

Ve a [Releases](../../releases/latest) y baja `DSH-Android-0.3.11-main-9dda8b0-arm64.apk`.

- **SHA-256:** `1c6b21c92d10a3475427a867c46bb4e487678ef2de26c222a0e5b990923ae306`
- **Tamaño:** 105 MB
- **ABI:** arm64-v8a
- **Android:** 10+ (minSdk 29, targetSdk 36)
- **Firma:** Android Debug (llave de compilación, no la del autor)

## Qué cambia contra el release oficial 0.3.11

| | Oficial v0.3.11 | Este build |
|:--|:--|:--|
| Código | tag v0.3.11 (6 nov) | main @ 9dda8b0 (14 dic) |
| Commits extra | — | 70 |
| Motor dsh | 0.2.2-rc.1 | 0.2.2-rc.5 |
| Node | 24.22.1 | 24.22.1 |

Incluye lo de esos 70 commits: imágenes en el chat (#102), comandos slash de plugins (#100),
endurecimiento de seguridad y compatibilidad API < 33 (13 dic), SSH remoto, etc.

## Instalación

1. Desinstala primero el DSH-Android oficial si lo tienes: la firma es distinta y no se instala encima.
2. Instala el APK (acepta el aviso de "desarrollador no verificado").
3. Ajustes → Apps → DSH-Android → Batería → **Sin restricciones** (ColorOS lo mata si no).

## Cómo se compiló

- JDK 21 (Amazon Corretto), Android SDK platform 37.2, build-tools 37.0.0.
- Librerías nativas (libnode, librig, JNI) precompiladas del release del autor, con hash verificado (`native/prebuilt.sh`).
- Motor: `js/build-engine.sh` (npm ci del lockfile + plugins).
- APK: `./gradlew :app:assembleRelease -Pdsh.engineOut=... -Pdsh.nativeOut=...`.

Único parche de tooling: `js/scripts/fetch-locked.mjs` se caía con npm 12 porque `npm pack --json`
devuelve un objeto y no un arreglo; se acepta ambas formas. Ver `fetch-locked.patch`.

## Aviso

- No se probó en un dispositivo real: aquí no hay Android. Compila, firma y pasa `apksigner verify`.
- Código fuente: https://github.com/jackwener/DSH-Android — licencia **AGPL-3.0**.
  Código con los cambios de estos builds (Command Code + WorkBuddy): https://github.com/sanluispropublicidad-ai/dsh-android
  Este repo solo distribuye el binario compilado y las notas de build.

## v0.3.11-wb1 — proveedor WorkBuddy (14 dic 2026)

Agrega **WorkBuddy** como proveedor nativo en la app (aparece en la lista de proveedores):

- **Motor (parche 26 a llm-service-lite):** para `workbuddy.ai` aplica la transformación del canal
  (system neutral, instrucciones reales movidas a un mensaje `user`, historial assistant con cabeza
  neutral) y agrega los 20 headers de atribución/conversación que exige el gate 11128.
- **App (Kotlin):** preset `WorkBuddy` con roster de modelos; la prueba de conexión
  (`ModelVerify.kt`) hace la misma transformación y manda los mismos headers; la lista de modelos
  sale del preset (no de `/models`, que WorkBuddy no expone).
- **Uso:** Ajustes → 模型服务 → agregar proveedor → **WorkBuddy**. En API Key pega el
  `accessToken` de tu sesión; en el header `X-User-Id` (ya viene prellenado el nombre) pega tu `uid`.
  En Windows: `$env:WB_API_KEY` y `$env:WB_WB_UID` (o `auth.accessToken` / `account.uid` en
  `~/.dsh/workbuddy-vault/<region>/<accountId>.json`).
- **Firma:** la misma llave debug de los builds anteriores (misma app id, versionCode 30).
- **No probado contra el upstream en vivo desde aquí** (sin token en el sandbox); sí verificado el
  APK (firma v2, motor empaquetado con el parche).

## v0.3.11-wb2 — botón "Iniciar sesión con WorkBuddy" dentro de la app (14 dic 2026)

Ya no hace falta la PC para sacar el token: el proveedor WorkBuddy trae un botón
**使用 WorkBuddy 账号登录 / Sign in with WorkBuddy** que hace el mismo flujo de login del
plugin oficial (`dsh-connect-workbuddy`):

1. `POST https://www.workbuddy.ai/v2/plugin/auth/state?platform=workbuddy` → `state` + `authUrl`
2. Abre `authUrl` en el navegador del teléfono (Custom Tab). Ahí entra el login de Google/WorkBuddy.
3. Sondea `GET /v2/plugin/auth/token?state=...` cada 2 s (hasta 10 min) hasta que llega el `accessToken`.
4. `GET /v2/plugin/account` para el `uid` (con el `sub` del JWT como respaldo).
5. Rellena solo el campo API Key con el `accessToken` y la fila `X-User-Id` con el `uid`; solo toca **Guardar**.

Archivos nuevos/tocados: `core/provider/WorkBuddyLogin.kt` (nuevo), `feature/settings/ProvidersUi.kt`,
`res/values{,-en}/strings.xml`, `app/build.gradle.kts` (versionCode 31, versionName 0.3.11-wb2).

- Firma: misma llave debug (instala encima de wb1 sin desinstalar).
- SHA-256: `35cdd78003ea6adf951c4890d506886c8db15c322bdc37cded6a7619155bd475`
- Probado desde el sandbox: el endpoint `auth/state` responde `code 0` con `state` y `authUrl`; el
  poll responde `11217 login ing...` mientras no hay login. El login completo con Google no se puede
  probar aquí (requiere tu cuenta en el navegador).

## v0.3.11-wb3 — arreglo: el botón de login no abría el navegador (14 dic 2026)

`WorkBuddyLogin.start()` hacía la llamada HTTP en el hilo principal (el `scope.launch` de Compose usa
Main), así que Android la tumbaba con `NetworkOnMainThreadException` antes de llegar a abrir el
navegador. Ahora `start()` y `poll()` corren en `Dispatchers.IO`. versionCode 32.

- SHA-256: `a2ddd572efaf9dc9fa84d34e246bb9e7af06dba3b3eab079e8d315d1fa7de076`

## v0.3.11-wb4 — login persistente y diagnóstico (14 dic 2026)

- El login pendiente (state + deadline) se guarda en SharedPreferences: si ColorOS mata la app
  mientras estas en el navegador, al volver a abrir el proveedor WorkBuddy el polling se reanuda solo.
- La linea de estado muestra el codigo del servidor mientras espera (p. ej. `11217 login ing...`).
- versionCode 33.
- SHA-256: `1194e2a2aa670cf340872b5ba201fc7476f2a9dc373bbfb2279914d2b28b6409`

## v0.3.11-cc1 — proveedor Command Code (14 dic 2026)

Agrega **Command Code** (suscripción Go / GOAT / Pro / Max) como proveedor del motor:

- **Motor (plugin `dsh-commandcode` 0.3.0 vendorizado, MIT):** registra la ruta `commandcode` y
  manda todo por el gateway de la CLI `POST /alpha/generate` (la API estilo OpenAI responde
  `403 upgrade_required` en plan Go). El plugin lee la key de `COMMANDCODE_API_KEY` /
  `COMMAND_CODE_API_KEY`; la app la pasa desde SecretStore o desde la key incrustada en el build
  (`BuildConfig.COMMANDCODE_KEY`, propiedad Gradle `dsh.commandCodeKey` / env `DSH_COMMANDCODE_KEY`).
- **Catálogo completo:** se listan los **115 modelos** del listado en vivo, no solo los del plan.
  Los que requieren plan superior aparecen con sufijo `(GOAT+)`, `(Pro+)` o `(Max)`; los modelos que
  el catálogo de la CLI aún no conoce también entran.
- **App (Kotlin):** tarjeta **Command Code** en Ajustes (pegar API key o iniciar sesión con el
  navegador por callback loopback, igual que la CLI), `CommandCode.kt` y envío de la key al
  entorno del motor (`EngineManager`).
- **Probado en vivo desde el sandbox** con una key real de plan Go: `whoami`, `/alpha/generate`
  (`pong`) y el listado de 115 modelos en el motor (6/6 checks).
- versionCode 34, versionName `0.3.11-cc1`.
- SHA-256: `d436b896ed206d5a0969f73d4e5876ddf51babc5392af299f188b967136c99ef`
