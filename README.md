# QR Scanner

Escáner de códigos QR y de barras para Android. Sin anuncios. 100% offline.
Kotlin + Jetpack Compose + CameraX + ML Kit.

## Características

- Escaneo de códigos QR y de barras en tiempo real
- Copiar resultado al portapapeles
- Abrir enlaces directamente si el código es una URL
- Sin anuncios, sin internet, sin trackers
- Detección offline con ML Kit de Google

## Instalar

Descarga el APK desde [releases](https://github.com/josearquillo/qr-scanner/releases)
e instálalo en tu dispositivo Android (mínimo Android 7.0 / API 24).

Al abrir el APK, Android pedirá permiso para instalar desde "orígenes
desconocidos" → acepta y listo.

## Compilar

Requisitos: JDK 17.

```bash
gradlew.bat :app:assembleDebug      # Debug APK
gradlew.bat :app:assembleRelease    # Release APK
```

El APK se genera en `app/build/outputs/apk/release/app-release.apk`.

## Info técnica

- **Min SDK**: 24 (Android 7.0)
- **Target SDK**: 35 (Android 15)
- **Java/Kotlin**: 17
- **Permisos**: solo cámara
- **Sin anuncios ni trackers**: no incluye ningún SDK de publicidad ni analítica
- **ML Kit**: detección de códigos offline, sin enviar datos a ningún servidor

## Licencia

© 2026 Jose Arquillo. Todos los derechos reservados.
