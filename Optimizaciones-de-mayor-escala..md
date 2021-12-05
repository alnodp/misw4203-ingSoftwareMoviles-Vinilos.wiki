## Optimizaciones
En esta última iteración, con el fin de mejorar el uso de recursos de CPU y Memoría de los dispositivos que utilizarían la aplicación, se optó por realizar las siguientes modificaciones:
### Corrutinas en solicitudes de información a red
> Se implementó corrutinas en los métodos de creación de álbum y asociación de canción a álbum, para que así, sus respectivos procesos de creación no interrumpan la navegación hacia la siguiente interfaz una vez creados los objetos y brindar una mejor experiencia.

### Caching de imágenes con Glide
> Aprovechando las bondades de Glide, logramos utilizar sus métodos internos en la historia de creación de una canción, donde en su respectivo formulario, mostramos una imagen de la cubierta del álbum al que se añadirá la canción. Para obtener la imagen se evalúa si:
> * La imagen está siendo utilizada en otra vista.
> * Si se tiene la imágen en caché, debido a que haya sido recientemente cargada.

> Además de ello, con esta herramienta pudimos colocar una imágen por defecto que es mostrada en caso no se encuentre una imágen o haya ocurrido un error al buscarla.

### Caching y actualización de lista de álbumes luego de una creación de álbum con éxito

> En esta iteración, al obtener la lista de álbumes a través de la consulta "Primero local luego red", cuando se creaba un álbum y eramos redirigidos a la vista de lista de álbumes, el álbum recientemente creado no se encontraba en dicha lista ya que no se realizaba un llamado a backend posterior a la creación. Por ello, se decidió que cada vez que se cree un álbum con éxito, se refrescaría el caché de los álbumes, y así, tener esta lista actualizada.