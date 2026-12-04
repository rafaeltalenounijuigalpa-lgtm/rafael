# Control de actividades – APK Android con GitHub Actions

Este proyecto contiene la aplicación web y una compilación automatizada para Android mediante GitHub Actions. No necesitas instalar Android Studio ni Gradle en tu computadora.

## Cómo generar el APK

1. Descomprime este ZIP.
2. Crea un repositorio en GitHub.
3. Sube **todo el contenido** de esta carpeta descomprimida al nivel principal del repositorio (incluida la carpeta oculta `.github`). Asegúrate de incluir `.github/workflows/compilar-apk.yml` (las carpetas que comienzan con punto pueden estar ocultas en tu explorador).
4. En GitHub, abre la pestaña **Actions**.
5. Selecciona **Compilar APK Android** y pulsa **Run workflow**. También se ejecutará automáticamente al subir cambios a `main` o `master`.
6. Cuando termine correctamente, abre la ejecución y descarga el artefacto **control-actividades-apk** en la sección **Artifacts**.
7. Descomprime el artefacto y encontrarás `app-debug.apk`. Pásalo al teléfono Android e instálalo. Es posible que Android solicite autorizar la instalación desde esa fuente.

## Qué hace el flujo

- Usa Node.js 20 y Java 17 en un runner de GitHub.
- Instala las dependencias de Capacitor.
- Genera la plataforma Android con `npx cap add android`.
- Sincroniza el contenido de `www/`.
- Ejecuta Gradle para crear `app-debug.apk`.
- Publica el APK como artefacto descargable durante 14 días.

## Datos importantes

- La primera compilación puede tardar varios minutos y depende de la disponibilidad de GitHub Actions y de los servidores de dependencias de Android/Gradle.
- El APK generado es de depuración (`debug`), adecuado para pruebas e instalación manual. No es una versión firmada de producción para Google Play.
- Los datos de la aplicación se guardan localmente en el dispositivo. Usa la opción de respaldo dentro de la app para conservarlos.
- La configuración de la app está en `capacitor.config.json`.
