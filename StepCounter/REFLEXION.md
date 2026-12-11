# Preguntas de reflexión

## 1. Sensor dedicado vs. acelerómetro

El `TYPE_STEP_COUNTER` hace el trabajo en un chip de bajo consumo que sigue activo aunque la pantalla esté apagada y mi app esté cerrada. Contar pasos con el acelerómetro significaría mantener mi propio proceso despierto, leer cientos de muestras por segundo y filtrar el ruido con un algoritmo que yo tendría que calibrar: no es lo mismo el movimiento de caminar con el teléfono en el bolsillo que en la mano, en una mochila o en un autobús con baches. El sensor dedicado ya viene ajustado por el fabricante y gasta mucha menos batería. Además, sus pasos ya se acumularon mientras la app no estaba abierta, algo que con el acelerómetro se perdería.

Si el celular no lo tiene, el código ya cubre lo mínimo: `getDefaultSensor` devuelve `null` y la app avisa que no hay contador en lugar de cerrarse. Para dar una alternativa real usaría `TYPE_STEP_DETECTOR` (que dispara un evento por paso) y, como último recurso, un detector propio con el acelerómetro: calcular la magnitud del vector, suavizarla y contar los picos que pasen un umbral con una separación mínima entre ellos. Le diría a la persona que el resultado en ese caso es aproximado.

## 2. Permiso en tiempo de ejecución

Android lo considera sensible porque los pasos revelan hábitos: a qué horas una persona se mueve, si pasa el día sentada, cuándo duerme o si salió de casa. Combinado con otros datos permite deducir bastante de su vida. Por eso el sistema obliga a pedirlo con el usuario presente y no basta con declararlo en el manifiesto.

En la pantalla no lanzaría el diálogo del sistema nada más abrir. Primero mostraría una explicación corta en lenguaje sencillo: "Necesitamos acceso a tu actividad física solo para contar tus pasos. Los datos se quedan en tu teléfono", con un botón "Continuar" que sí abre el diálogo. Si lo rechaza, la app seguiría abriendo y mostraría un estado claro (el contador en cero y un mensaje de por qué no cuenta) con un botón para volver a intentarlo. Si marcó "no volver a preguntar", el botón llevaría a los ajustes de la app, porque el sistema ya no mostraría el diálogo. Hoy mi código solo muestra un texto; sería lo primero que mejoraría.

## 3. Un contador acumulado

`StepStore` guarda en `SharedPreferences` dos datos: la fecha y el valor del sensor en el primer registro del día (`baseline`). Los pasos de hoy son el total actual menos ese valor. Si cambia la fecha, toma el total actual como nuevo punto de partida. Si el total es menor que el `baseline`, concluye que el teléfono se reinició y usa 0.

Lo que no cubre bien:
- **Reinicio a mitad del día:** cuando el teléfono se reinicia, el sensor vuelve a cero y yo pongo el `baseline` en 0, pero los pasos que ya se habían dado antes del reinicio se pierden de la cuenta de hoy. Habría que guardar un acumulado del día aparte.
- **App cerrada durante horas:** el sensor sigue contando, pero mi app solo calcula cuando recibe un evento. Si la primera apertura del día es a las 6 p. m., el `baseline` se fija en ese momento y los pasos de la mañana quedan fuera. Sale un número menor al real.
- **Cambio de huso horario o de fecha:** la fecha se calcula con el reloj local. Si la persona viaja o cambia la hora manualmente, el "día" puede cambiar o repetirse y el conteo se reiniciaría sin motivo.
- **Sin historial:** solo existe un `baseline`, así que al cambiar de día se pierde el dato de ayer.

Para un historial confiable usaría una base de datos Room con una fila por día (fecha, pasos) y guardaría el valor del sensor junto con la hora de cada lectura. Para no depender de que la app esté abierta, registraría el sensor con una latencia máxima de reporte o usaría un trabajo periódico con WorkManager que lea el total y lo guarde. Otra opción es consultar Health Connect, que ya guarda los pasos del día sin que mi app tenga que estar en ejecución.

## 4. Privacidad y batería

Guardar los datos solo en el dispositivo evita que existan en un servidor ajeno, así que no pueden filtrarse en una brecha, venderse ni pedirse por un tercero. La persona mantiene el control: si desinstala la app, los datos desaparecen con ella. Además no hace falta conexión ni cuenta, y se gasta menos batería porque no hay envíos de red.

Si quisiera sincronizar con un servidor, tomaría estas decisiones: pedir un consentimiento aparte y explícito (no mezclado con el permiso del sensor); enviar lo mínimo, por ejemplo pasos por día en vez de lecturas con hora y lugar; usar HTTPS y cifrar los datos guardados; permitir borrar la cuenta y todos los datos desde la propia app; y sincronizar por lotes, de preferencia con WorkManager y con red disponible, para no despertar la radio con cada paso. También tendría que escribir una política de privacidad y revisar la normativa de datos personales aplicable.

## 5. Mejoras y a quién ayuda

Agregaría una **meta diaria con historial semanal**: una barra de progreso hacia la meta y una gráfica de siete columnas con los últimos días. La meta le da sentido al número, que solo, de manera aislada, dice poco, y el historial muestra tendencias.

Una app así ayuda sobre todo a:
- **Personas mayores o en recuperación**, a quienes el médico recomienda caminar un poco más cada semana. Para ellas la meta debería ser baja y ajustable, con letra grande, alto contraste y botones amplios, y sin avisos que presionen.
- **Personas con vida sedentaria** (trabajo de oficina, estudio). Les serviría un recordatorio suave si llevan horas sin moverse.
- **Personas con baja visión**: el diseño tendría que funcionar con TalkBack, con `contentDescription` y el número leído en voz alta, además de no depender solo del color para indicar el avance.

En todos los casos el diseño cambiaría hacia menos competencia y más constancia: mensajes amables al fallar un día en lugar de "perdiste tu racha", y la posibilidad de compartir el avance con un familiar solo si la persona lo decide.
