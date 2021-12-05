## Monkey tests con ADB

En las pruebas monkey, al igual que en la iteración anterior decidimos no implementar ninguna limitación en los tests con el fin de que su ejecución explorará escenarios más allá de los que a nosotros se nos ocurriría explorar. Por este motivo, el proceso de ejecución de estos test fue:

1. Generación de la apk a través de Andrid-Studio. Build > Build bundle(s) / APK(s) > Build APK(s).
2. Nos ubicamos a través de la terminal en la ubicación donde se generó el apk, y para instalar el apk a testear en el dispositivo ejecutamos el siguiente comando:

    `adb install app-debug.apk`

3. Para realizar la prueba se realizó el siguiente comando, el cuál nos mostraba el log de las acciones que iba ejecutando el monkey:

    `sudo adb shell monkey -p com.example.proyectomoviles -v 1000 --hprof`

Además de ello, para evitar que el monkey genere datos al crear álbumes y canciones en el backend principal (el que utilizan todos los grupos), se utilizó el siguiente repositorio backend, el cuál es una copia del principal:

    `https://floating-tor-20058.herokuapp.com/`

### Resultados obtenidos

Al realizar los tests pudimos evidenciar lo siguiente:

* Los formularios permitían el uso de símbolos en campos donde se solicitaban datos netamente numéricos. Dicha evidencia sirvió para aplicar las validaciones correspondientes.
* El botón de atrás y el botón cancelar de la vista del formulario de creación de álbum nos llevaba a una vista de álbumes donde ningún álbum se mostraba. La corrección se realizó al ajustar el ciclo de vida de la vista de álbumes.


