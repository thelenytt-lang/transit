# BloxyHaven Tránsito para Android

Proyecto Android Studio tipo WebView para abrir el sitio web existente:
https://movilidadenlinea.byethost22.com/

## IMPORTANTE: subir correctamente a GitHub

Este ZIP ya tiene la estructura preparada para que `settings.gradle` quede en la raíz del repositorio. Al abrir el ZIP, debes ver directamente estos elementos:

- `.github/`
- `app/`
- `build.gradle`
- `gradle.properties`
- `settings.gradle`

No subas una carpeta contenedora adicional. En GitHub, la pestaña **Code** debe mostrar esos elementos directamente.

## Crear el APK

1. Sube TODO el contenido de este ZIP a la raíz del repositorio `thelenytt-lang/transito`, reemplazando los archivos Android anteriores.
2. Conserva la carpeta `.github/workflows/` y el archivo `android.yml` que vienen aquí.
3. En GitHub abre **Actions**.
4. Selecciona **Crear APK de BloxyHaven Transito** y pulsa **Run workflow** (también se ejecuta al hacer push a `main` o `master`).
5. Cuando termine correctamente, abre la ejecución y descarga el artefacto **BloxyHaven-Transito-APK**.

El APK estará dentro del artefacto como `app-debug.apk`.

## Características

- Abre el portal web existente dentro de la aplicación.
- Conserva cookies y sesión web.
- Permite JavaScript y almacenamiento web.
- Permite seleccionar archivos y evidencias.
- Gestiona solicitudes web de cámara y micrófono.
- Mantiene dentro de la app los enlaces del portal y abre enlaces externos en el navegador.

## Requisitos del flujo

GitHub Actions instala Java 17, Gradle 8.9 y Android SDK 35. No requiere subir `gradlew`.

## Nota

Esta primera versión depende de la conexión a internet y del sitio web. El APK de depuración sirve para pruebas; antes de distribuirlo ampliamente, hay que probar inicio de sesión, cámara, selección de fotos y carga de evidencias en un teléfono Android.
