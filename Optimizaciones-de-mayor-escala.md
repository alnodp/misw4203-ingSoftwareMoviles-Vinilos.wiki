## Optimizaciones
Con el fin de mejorar el uso de recursos de CPU y Memoría de los dispositivos que utilizarían la aplicación, se optó por realizar las siguientes modificaciones:
### Corrutinas en solicitudes de información a red
> La implementación de corrutinas ayuda a que las operaciones de larga duración no interrumpan la ejecución del hilo principal dedicado a la aplicación, y sobre todo, a la interfaz gráfica de usuario, lo cuál brinda una mejor experiencia.

### Caching de imágenes con Glide
> Aprovechando las bondades de Glide, logramos utilizar sus métodos internos para obtener una imágen evaluando si:
> * La imagen está siendo utilizada en otra vista.
> * Si se tiene la imágen en caché, debido a que haya sido recientemente cargada.

> Además de ello, con esta herramienta pudimos colocar una imágen por defecto que es mostrada en caso no se encuentre una imágen o haya ocurrido un error al buscarla.

> La implementación se ha dado en todas las vistas de lista y detalle que muestran una imágen obtenida a través de url (Cubiertas de álbum o imágenes de artistas)

### Caching de listas principales de aplicación: Álbumes, Artistas y Coleccionistas

> En la aplicación hemos identificado que cada vez que hacemos consultas a las listas principales de álbumes, coleccionistas o artistas, se hace una solicitud a la red que toma algunos segundos para poder visualizar los datos. Esto es debido a que la lista es extensa y a que se tiene que hacer una consulta a un servidor backend que normalmente está inactivo antes de la primera request.

> Para evitar estas constantes solicitudes con información principal de la app, hemos decidido aprovechar que en esta entrega aún las listas tienen un tamaño fijo debido a que no hay HU's de creación, e implementar Caching de esta data, así, solo la espera prolongada de una lista será en la primera solicitud a backend, pero en las posteriores ya se tendrá almacenada la información.