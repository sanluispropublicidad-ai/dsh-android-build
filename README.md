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
  Este repo solo distribuye el binario compilado y las notas de build.
