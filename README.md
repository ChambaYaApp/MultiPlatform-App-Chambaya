# ChambaYa - App multiplataforma (Flutter)

Versión multiplataforma de **ChambaYa**, hecha con Flutter. Es la misma idea de la app Android nativa: conectar **contratantes** con **chambeadores** para trabajos temporales o por turnos, consumiendo el [Backend de ChambaYa](https://github.com/ChambaYaApp/Backend-ChambaYa).

## Funcionalidades

- Autenticación con sesión guardada de forma segura
- Home con mapa de trabajos cercanos
- Turnos: crear trabajos con ubicación en el mapa y gestionarlos
- Mensajes
- Notificaciones (lista y marcar todas como leídas)
- Perfil

## Tecnologías

- Flutter / Dart (SDK ^3.12)
- `flutter_bloc` para el estado
- `get_it` para inyección de dependencias
- `http` para consumir la API
- `flutter_secure_storage` y `sqflite` para almacenamiento local
- `flutter_map` (OpenStreetMap), `geolocator` y `geocoding` para mapa y ubicación

## Estructura

```txt
lib/
├── core/       # inyección de dependencias (di) y almacenamiento (storage)
└── features/   # un módulo por funcionalidad, cada uno con data / domain / presentation
    ├── auth
    ├── home
    ├── shifts
    ├── messages
    ├── notifications
    ├── profile
    └── navigation
```

El repo trae las carpetas de plataforma de Flutter (`android`, `ios`, `web`, `windows`, `linux`, `macos`).

## Cómo ejecutarlo

```bash
flutter pub get
flutter run
```

Para generar el APK de Android:

```bash
flutter build apk --release
```

Si usas un backend local desde el emulador de Android, la URL base es `http://10.0.2.2:8080/api/v1/`.

## Ramas

- `develop`: rama de trabajo
- `main`: rama estable
- `feature/*`: una rama por funcionalidad (auth, home, shifts, messages, profile, notification, navigation)

## Repos relacionados

- [Backend-ChambaYa](https://github.com/ChambaYaApp/Backend-ChambaYa)
- [App-Native-Android-ChambaYa](https://github.com/ChambaYaApp/App-Native-Android-ChambaYa)
- [Landing-ChambaYa](https://github.com/ChambaYaApp/Landing-ChambaYa)
- [chambaya-multiplatform-app-distribution](https://github.com/ChambaYaApp/chambaya-multiplatform-app-distribution) (APK de esta app)
