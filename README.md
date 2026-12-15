# Agenda de Tareas - Flutter + SQLite

Proyecto basado en el instructivo SENA **Flutter_SQLite_Registro_Tareas**.

## Requisitos
- Flutter SDK instalado.
- Android Studio con Android SDK y un emulador configurado, o un celular Android con depuración USB.
- Visual Studio Code con las extensiones Flutter y Dart.

> SQLite mediante `sqflite` funciona en Android/iOS/macOS; no se ejecuta directamente en Chrome.
> Este paquete contiene el código fuente y configuración de dependencias. Para obtener las carpetas nativas Android/iOS completas, crea primero un proyecto Flutter con `flutter create agenda_tareas` y reemplaza/agrega los archivos de este ZIP.

## Instalación
1. Descomprime el ZIP.
2. Abre una terminal en la carpeta `agenda_tareas`.
3. Ejecuta:
   ```bash
   flutter pub get
   ```
4. Comprueba los dispositivos:
   ```bash
   flutter devices
   ```
5. Inicia un emulador Android o conecta un celular con depuración USB.
6. Ejecuta:
   ```bash
   flutter run
   ```

## Estructura
```text
lib/
├── main.dart
├── models/
│   └── tarea.dart
├── database/
│   └── database_helper.dart
└── screens/
    └── registro_tarea_page.dart
```

## Base de datos
La base local se llama `agenda_tareas.db` y contiene la tabla:

```sql
CREATE TABLE tareas (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  descripcion TEXT NOT NULL,
  fecha TEXT NOT NULL
);
```

## Pruebas sugeridas
1. Pulsar Registrar tarea con campos vacíos: deben aparecer validaciones.
2. Escribir una descripción de menos de 5 caracteres: debe mostrar error.
3. Seleccionar fecha: el calendario no permite fechas anteriores a hoy.
4. Registrar una tarea: debe aparecer confirmación con su número.
5. Registrar más tareas: los identificadores deben aumentar.
6. Cerrar y abrir la aplicación: los registros deben seguir visibles.

## Nota
El instructivo plantea como actividad principal registrar tareas y comprobar su persistencia en SQLite. La lista de tareas incluida en esta versión permite visualizar los registros guardados.
