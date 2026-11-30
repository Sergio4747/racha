# STREAK — Android

Aplicación privada para registrar entrenamientos y mostrar una notificación persistente con la racha actual.

## Comportamiento
- Los datos se guardan localmente en el teléfono (SharedPreferences); no hay cuenta ni servidor.
- Un entrenamiento o partido de fútbol registrado suma una sesión.
- Se permiten hasta dos días completos de descanso entre sesiones. Si pasan más de tres días desde la última sesión, la racha vence.
- La notificación es persistente (`ongoing`) mientras Android mantenga activo el servicio en primer plano.

## Compilar APK
1. Abrir esta carpeta desde Android Studio (versión reciente).
2. Esperar la sincronización de Gradle.
3. Ir a **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. El APK de depuración queda en `app/build/outputs/apk/debug/app-debug.apk`.
5. Pasarlo al Samsung e instalarlo. Autorizar notificaciones cuando Android lo solicite.

## Importante en Samsung
Android puede detener servicios por ahorro de batería. Para maximizar la persistencia, permitir notificaciones y, si el sistema lo limita, configurar STREAK en **Ajustes > Aplicaciones > STREAK > Batería > Sin restricciones**. La notificación aparece en el panel de notificaciones; en la barra de estado Android muestra un icono, no el texto completo.

## Compilar desde el celular usando GitHub Actions (sin PC)
1. Crear un repositorio nuevo en GitHub.
2. Descomprimir este ZIP y subir el contenido de la carpeta `STREAK` al repositorio (incluida la carpeta oculta `.github`).
3. Abrir la pestaña **Actions** del repositorio y ejecutar **Build STREAK APK** con **Run workflow** (o esperar a que termine el primer build tras subir los archivos).
4. Abrir la ejecución terminada y descargar el artefacto **STREAK-APK**.
5. Descomprimirlo en el teléfono, abrir `app-debug.apk` y permitir la instalación desde esa fuente.
