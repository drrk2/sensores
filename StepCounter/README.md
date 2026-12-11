# StepCounter

App de Android en Kotlin que cuenta los pasos del día con el sensor de pasos del celular (`Sensor.TYPE_STEP_COUNTER`).

Autor: Julio Cesar Salazar Serrano · Asignatura: Soluciones de programación móvil

## Qué hace

- Obtiene el sensor con `SensorManager.getDefaultSensor(Sensor.TYPE_STEP_COUNTER)`, llamado desde el contexto de la actividad con `getSystemService(Context.SENSOR_SERVICE)`.
- Pide el permiso `ACTIVITY_RECOGNITION` en tiempo de ejecución (Android 10 o superior).
- Muestra los pasos de hoy en pantalla.
- Guarda en `SharedPreferences` el punto de partida de cada día (`StepStore`), porque el sensor devuelve el total acumulado desde que se encendió el teléfono.
- Tiene un botón para reiniciar el conteo.
- Si el dispositivo no tiene el sensor, lo avisa en pantalla en lugar de fallar.

## Estructura

```
StepCounter/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
└── app/src/main/
    ├── AndroidManifest.xml
    ├── java/com/example/stepcounter/
    │   ├── MainActivity.kt   (sensor, permiso y pantalla)
    │   └── StepStore.kt      (punto de partida diario)
    └── res/ (layout y valores)
```

## Cómo ejecutarlo

1. Abre la carpeta del proyecto con Android Studio (File → Open) y espera a que Gradle sincronice.
2. Conecta un celular real con depuración USB activada. El emulador normalmente no trae sensor de pasos.
3. Presiona Run y acepta el permiso de actividad física.
4. Camina con el teléfono en la mano o en el bolsillo y observa cómo sube el contador. Los primeros pasos pueden tardar unos segundos, porque el sensor agrupa los eventos para ahorrar batería.

## Reflexión

Las respuestas a las 5 preguntas están en [REFLEXION.md](REFLEXION.md).
