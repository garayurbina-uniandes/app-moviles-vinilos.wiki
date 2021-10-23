
## Contexto

Usted ha sido contratado por la empresa The Software Design Company (TSDC) para crear la versión para dispositivos móviles de la aplicación Vinilos. Queremos aprovechar su experiencia previa en desarrollo de aplicaciones. En esa medida, para la versión móvil se usará una API REST que está previamente desarrollada y es muy similar a la API que estamos usando en la versión web de Vinilos. El reto principal con la versión móvil de Vinilos es replicar la funcionalidad existente, teniendo en cuenta las restricciones de diseño que imponen los dispositivos móviles a nivel de hardware, políticas del sistema operativo Android y su modelo de programación.

## Estimación y planeación del Backlog

Para la estimación de las historias de usuario HU se realizó un planning poker donde se utilizó como HU base la Historia de usuario 1, Consultar catálogo de álbumes con un peso de 5 puntos de historia PHU. En este planning poker se estimaron las 8 historias de usuario.

Debido a que todos los miembros del equipo carecen de experiencia de desarrollo en Kotlin, se decidió iniciar el primer Sprint con 2 HU de 5 PHU, para tener en cuenta la curva de aprendizaje y realizar pair programming entre los miembros del equipo.

Para el segundo Sprint, se tienen proyectadas 3 HU de 5 PHU, teniendo en cuenta que el equipo tendrá más conocimientos para abordar esta carga extra.

Finalmente, se dejaron las historias más complejas para el tercer Sprint en donde se desarrollarán 2 HU de 7 PHU y 1 HU de 5 PHU

## Backlog


|Código|	Nombre|	Descripción|PHU
|-------|-------------|------------|---|
|HU01|	Consultar catálogo de álbumes|	Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan|5|
|HU02|	Consultar la información detallada de un álbum|Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él|5|
|HU03|	Consultar el listado de artistas| Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan|5|
|HU04|  Consultar la información detallada de un artista|  Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él|5|
|HU05|  Consultar listado de coleccionistas|  Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese|5|
|HU06|  Consultar la información detallada de coleccionista|  Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales|5|
|HU07|  Crear un álbum|	Como coleccionista quiero agregar un álbum al listado|7|
|HU08| Asociar tracks con un álbum|	Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo|7|
