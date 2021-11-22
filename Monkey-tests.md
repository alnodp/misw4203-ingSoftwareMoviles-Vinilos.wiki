### Monkey tests con ADB

En las pruebas monkey decidimos no implementar ninguna limitación en los tests con el fin de que su ejecución explorará escenarios más allá de los que a nosotros se nos ocurriría explorar. Por este motivo, el proceso de ejecución de estos test fue:

1. Generación de la apk a través de Andrid-Studio. Build > Build bundle(s) / APK(s) > Build APK(s).
2. Nos ubicamos a través de la terminal en la ubicación donde se generó el apk, y para instalar el apk a testear en el dispositivo ejecutamos el siguiente comando:

    `adb install app-debug.apk`

3. Para realizar la prueba se realizó el siguiente comando, el cuál nos mostraba el log de las acciones que iba ejecutando el monkey:

    `sudo adb shell monkey -p com.example.proyectomoviles -v 1000 --hprof`

### Resultados obtenidos

* Los resultados de las pruebas monkey en la aplicación fueron reveladoras ya que nos mostraron un bug en la aplicación, la cuál no abríamos visualizado realizando pruebas manuales. El error que se mostró fue que la app tiene un error al ejecutarse con el wifi apagado, donde a pesar de tener un CacheManager que envía una List vacía del modelo que corresponde, este tipo no es soportado por la aplicación y termina cayéndose. Dicho error será observado en una Issue para su respectiva evaluación y corrección.


