# Guía de despliegue

Esta guía explica cómo preparar y desplegar AirCheck Galicia en distintas plataformas soportadas por Flutter.

## Android

### Requisitos previos

Para compilar en Android se necesita:

- Flutter instalado.
- Android Studio instalado.
- Android SDK configurado.
- JDK instalado.
- Un emulador o dispositivo físico Android.

Comprobar instalación:

```bash
flutter doctor
```

### Instalar dependencias

```bash
flutter pub get
```

### Ejecutar en Android

Con un emulador o móvil conectado:

```bash
flutter run
```

### Generar APK de release

```bash
flutter build apk --release
```

El APK se genera normalmente en:

```text
build/app/outputs/flutter-apk/app-release.apk
```

### Instalar APK en un dispositivo

Con el móvil conectado por USB:

```bash
adb install build/app/outputs/flutter-apk/app-release.apk
```

### Firma del APK

Para publicar una app Android es necesario firmarla con una keystore.

Pasos generales:

1. Crear una keystore.
2. Configurar `key.properties`.
3. Configurar la firma en `android/app/build.gradle`.
4. Ejecutar:

```bash
flutter build apk --release
```

En esta práctica la firma completa se documenta como parte del proceso de despliegue, pero no es necesario publicar en Google Play.

## Web

### Generar versión web

```bash
flutter build web
```

La salida se genera en:

```text
build/web/
```

### Probar localmente

Se puede servir la carpeta `build/web` con un servidor local.

Ejemplo:

```bash
cd build/web
python -m http.server 8000
```

Después abrir:

```text
http://localhost:8000
```

### Desplegar en GitHub Pages

Pasos generales:

1. Ejecutar `flutter build web`.
2. Subir el contenido de `build/web` a una rama o carpeta preparada para GitHub Pages.
3. Activar GitHub Pages desde Settings.
4. Seleccionar la rama y carpeta de publicación.

### Desplegar en Firebase Hosting

Pasos generales:

1. Instalar Firebase CLI.
2. Iniciar sesión.
3. Ejecutar:

```bash
firebase init hosting
```

4. Seleccionar `build/web` como carpeta pública.
5. Desplegar:

```bash
firebase deploy
```

## iOS

Esta sección es informativa.

### Requisitos previos

Para compilar en iOS se necesita:

- macOS.
- Xcode.
- Cuenta de Apple Developer.
- Flutter configurado para iOS.

Comprobar instalación:

```bash
flutter doctor
```

### Compilar para iOS

```bash
flutter build ios --release
```

La distribución final debe realizarse desde Xcode o mediante herramientas de Apple.

## Windows

### Activar soporte para Windows

```bash
flutter config --enable-windows-desktop
```

### Compilar para Windows

```bash
flutter build windows
```

La salida se genera en:

```text
build/windows/
```

## Revisión antes de desplegar

Antes de generar una versión final:

```bash
flutter analyze
flutter test
flutter pub get
```

También se debe comprobar que:

- La app carga datos correctamente.
- Las gráficas se muestran bien.
- El PDF se genera.
- No hay errores en consola.