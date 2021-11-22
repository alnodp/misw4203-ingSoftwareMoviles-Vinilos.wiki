## Pruebas



## Inventario Pruebas

| Identificador prueba | Nombre Prueba                | Ubicacion Prueba en el proyecto                      | Descripcion Prueba                                                                                                                                                                                                              | Tipo de Prueba | Identificador HU |
|----------------------|-----------|------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|---------|
| P001 | Prueba E2E HU Listar Albumes |  com.example.proyectomoviles.ListarAlbumesHUTest | La prueba navega a la sección de Albumes, comprueba que el RecyclerView haya cargado exitosamente, luego filtra los resultados buscando una canción específica y comprueba que dicha canción se encuentre en los resultados.  | E2E            | HU01 |
| P002 | Prueba E2E HU Listar Artistas | com.example.proyectomoviles.ListarArtistasHUTest | La prueba navega a la sección de Artistas, comprueba que el RecyclerView haya cargado exitosamente, luego filtra los resultados buscando un artistas en específico y comprueba que dicho artista se encuentre en los resultados. | E2E | HU03 |                                                                                                                                                                                                                                              
| P003 | Prueba E2E HU Detalle de Album | com.example.proyectomoviles.ConsultarAlbumTest | La prueba navega a la sección de Albumes, comprueba que el RecyclerView haya cargado exitosamente, luego elige el primer Album para consultar el detalle, posteriormente comprueba que se haya cargado el detalle del album correcto, verificando la información y recorriendo cada pestaña de información adicional: Canciones, Interpretes y Comentarios | E2E | HU02 |                                                                                                                                                                                                                            



| P004 | Prueba E2E HU Detalle de un Artista | com.example.proyectomoviles.ConsultaArtistaTest | La prueba navega a la sección de Artistas, comprueba que el RecyclerView haya cargado exitosamente, luego elige el primer Artista para consultar el detalle, posteriormente comprueba que se haya cargado el detalle del Artista correcto, verificando la información y recorriendo cada pestaña de información adicional: Albumes y Premios | E2E | HU04 |

| P005 | Prueba E2E HU Listar coleccionistas | com.example.proyectomoviles.ListarColeccionistasHUTest | La prueba navega a la sección de Coleccionistas, comprueba que el RecyclerView haya cargado exitosamente, luego filtra los resultados buscando un coleccionista específico y comprueba que dicho coleccionista se encuentre en los resultados. | E2E | HU05 |

| P006 | Prueba E2E HU Detalle de Coleccionista | com.example.proyectomoviles.ConsultarColeccionistaTest | La prueba navega a la sección de Coleccionistas, comprueba que el RecyclerView haya cargado exitosamente, luego elige el primer Album para consultar el detalle, posteriormente comprueba que se haya cargado el detalle del coleccionista correcto, verificando la información y recorriendo cada pestaña de información adicional: Albumes, Artistas favoritos y Comentarios | E2E | HU06 |

## Resultados pruebas en dispositivos:
| ID Prueba/Dispositivo | Lollipop API 21 | Marshmallow API 23 | Nougat API 24 | Oreo API 26 | Pie API 28 | Q API 29 | R API 30 |
|-----------------------|-----------------|--------------------|---------------|-------------|------------|----------|----------|
| P001                  | Exitoso         | Exitoso            | Exitoso       | Exitoso     | Exitoso    | Exitoso  | Exitoso  |
| P002                  | Exitoso         | Exitoso            | Exitoso       | Exitoso     | Exitoso    | Exitoso  | Exitoso  |
| P003                  | Exitoso         | Exitoso            | Exitoso       | Exitoso     | Exitoso    | Exitoso  | Exitoso  |
| P004                  | Exitoso         | Exitoso            | Exitoso       | Exitoso     | Exitoso    | Exitoso  | Exitoso  |
| P005                  | Exitoso         | Exitoso            | Exitoso       | Exitoso     | Exitoso    | Exitoso  | Exitoso  |
| P006                  | Exitoso         | Exitoso            | Exitoso       | Exitoso     | Exitoso    | Exitoso  | Exitoso  |