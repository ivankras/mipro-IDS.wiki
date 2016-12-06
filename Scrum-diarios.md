#Sprint 1
Scrum Master: Iván Krasowski Bissio

##Día 1 (2/11)
**¿Qué hicimos hoy?**

_Agregamos las gemas devise y bootstrap-sass. Definimos los modelos de usuario y administrador con la nueva gema instalada (devise). Solucionamos los errores surgidos por utilizar dicha gema. Definimos el controlador y la vista de los logros. Borramos el modelo administrador, que es innecesario, reemplazándolo por un atributo boolean dentro del usuario. Empezamos la historia de ver el listado de logros. Agregamos la def index en el controlador de logros. Implementamos una parte de la vista del listado de logros. Empezamos la historia de crear un nuevo logro. Formamos una base para la vista del layout (pantalla general) y del new de logro._

**¿Qué problemas tuvimos?**

_Desconocimiento de la implementación y funcionalidad de la gema devise. Problemas con GitHub. No poder visualizar el resultado de lo realizado en el servidor local. Falta de experiencia con RoR: no tener claro cómo comenzar a trabajar con una historia._

**¿Qué haremos mañana?**

_Definir parte de las vistas de inicio y cierre de sesión. Seguir investigando la gema devise. Seguir solucionando los atracos en GitHub. Seguir con la historia de ver el listado de logros. Investigar y avanzar en el desarrollo de las vistas del layout (poco) y de logro nuevo._

##Día 2 (3/11)
**¿Qué hicimos hoy?**

_Armamos controladores para usuarios y aplicación. Definimos la inicialización del puntaje del usuario en cero. Implementamos todo lo referido a la visualización de los logros, sin contemplar el correcto funcionamiento de los botones. Solucionamos conflictos y logramos ver el resultado de lo realizado en el servidor local. Buscamos soluciones para las vistas del layout y la creación de un logro, y las implementamos (no sabemos si correctamente); generamos la vista para editar un logro._

**¿Qué problemas tuvimos?**

_Desconocimiento sobre: cómo hacer el inicio de sesión; pasos a seguir para que el botón de eliminar funcione adecuadamente; cómo aplicar Bootstrap ni dónde ubicar los stylesheets; cómo se comunica la vista con el controller; si nuevas funciones se definen en el controller o en el model; cómo manejar un problema de validación del rango de un logro creado/modificado; diferencia entre edit y update. Incapacidad de solucionar el error que aparece cuando intentamos ver la vista de "nuevo logro" en el servidor. Etcétera._

**¿Qué haremos mañana?**

_Preguntar sobre dudas. Empezar con la vista del inicio de sesión. Consultar acerca del funcionamiento del botón de eliminar. Comenzar la historia de usuario que refiere a la visualización de los favores publicados. Añadir mejoras en lo que respecta al estilo e interfaz del sitio en general. Tratar de solucionar los problemas de hoy consultando. Escribir HTML y CSS para el layout y las vistas de new y edit._

##Día 3 (4/11)
**¿Qué hicimos hoy?**

_Trabajamos con las vistas de las sesiones, añadiendo y modificando los atributos necesarios de los modelos. Añadimos mejoras en lo que respecta al estilo e interfaz del sitio en general. El botón de editar y el de eliminar fueron implementados correctamente. Eliminamos la gema bootstrap para añadir manualmente los archivos que permiten utilizar los recursos que la gema provee. Modificamos la base de datos por defecto (sqlite3) por la seleccionada para el desarrollo del sistema (PostgreSQL). Comenzamos con la historia de usuario que refiere a la visualización de los favores publicados. Avanzamos bastante con HTML y CSS; entendimos más la relación MVC. Dimos estilo a los formularios de creación y modificación de logros; definimos su funcionalidad, validaciones, etc (falta optimizar). Definimos un header para el layout principal del sitio y le impusimos un estilo (también puede mejorarse)._

**¿Qué problemas tuvimos?**

_Estética de las historias relativas a las sesiones y comprensión de la gema devise. Imposibilidad de concretar la finalización de la historia de usuario hasta definir por completo la estética general del sitio. Muchos lenguajes de programación diferentes, en conjunto con un framework que seguimos intentando entender. Siguen existiendo altercados con el manejo de GitHub._

**¿Qué haremos mañana?**

_Terminar con la estética del registro e inicio de sesión de usuarios y trabajar con el cierre de sesión. Continuar con la historia de usuario de visualización de los favores. Continuar con las mejoras en la estética del sitio en general. Avanzar hacia la historia de eliminación de logro._

##Día 4 (5/11)
**¿Qué hicimos hoy?**

_Arreglos menores. No avanzamos._

**¿Qué problemas tuvimos?**

_Surgimiento de otras actividades con una prioridad mayor, ocupantes de tiempo y energía._

**¿Qué haremos mañana?**

_Aquello esperado, en un comienzo, para el día de hoy_

##Día 5 (6/11)
**¿Qué hicimos hoy?**

_Avanzamos con la visualización del listado de favores y sus respectivos detalles. Agregamos el campo "sexo" al modelo del usuario._

**¿Qué problemas tuvimos?**

_Modificación del huso horario del timestamps. Funcionamiento del archivo .gitignore_

**¿Qué haremos mañana?**

_Botones de inicio y cierre de sesión. Indagar más acerca del timestamps. Modificar las imágenes, colocando las correctas en su lugar. Verificar si es correcto agregar el nombre de usuario en el detalle de cada favor según la especificación del software. Continuar con las mejoras en la estética del sitio en general. Avanzar hacia la historia de eliminación de logro._

##Día 6 (7/11)
**¿Qué hicimos hoy?**

_El botón de inicio/cierre de sesión. Cambiamos imágenes y la zona horaria en timestamps. Avanzamos en las validaciones de create y update de logro. Generamos el código en destroy de logro._

**¿Qué problemas tuvimos?**

_Personalización de la posición del botón y el color del link de inicio/cierre sesión. Problemas con GitHub. Las validaciones de logro no tiran más error, pero no funcionan correctamente._

**¿Qué haremos mañana?**

_Ver por qué no anda el sign up. Ver por qué no andan las validaciones de logro. Mejorar vistas. Verificar si es correcto agregar el nombre de usuario en el detalle de cada favor según la especificación del software (pendiente desde día 5)._

##Día 7 (8/11)
**¿Qué hicimos hoy?**

_Agregamos el botón de "Nuevo logro" al listado de logros. Dimos por finalizada la historia de usuario ligada al listado de logros. Corregimos la vista del listado y detalle de favores para que cada favor solicitado se muestre junto a su imagen correspondiente. Agregamos un límite de 140 caracteres para la descripción de cada favor en la vista correspondiente al listado de favores (la descripción puede leerse en su totalidad ingresando al detalle de cada favor). Acomodamos (en vista y funcionalidad) el botón de inicio/cierre sesión y añadimos el botón de "Registrate". Comprobamos el buen funcionamiento del proceso de registro de un usuario._

**¿Qué problemas tuvimos?**

_Inconvenientes con el agregado del nombre del usuario correspondiente a cada favor publicado. Conversión de lenguaje al pasar un helper a partial._

**¿Qué haremos mañana?**

_Definir funcionamiento del botón de Comentarios. Buscar alternativas para que cada favor muestre al usuario que lo solicita. Finalizar todo lo correspondiente a vistas de registro, inicio y cierre de sesión. Solucionar validaciones de logro (consultar). Ver por qué en el listado de logros se siguen viendo los borrados. Comenzar el proceso de subida del sistema a Heroku._

##Día 8 (9/11)
**¿Qué hicimos hoy?**

_Añadimos el nombre de usuario correspondiente a cada favor publicado. Agregamos los comentarios, cambiando la estética de la visualización de cada favor. Agregamos un botón "Ofrecerme". Mejoramos de las vistas de: registro, inicio de sesión.  Corregimos el informe por :success. Logramos el normal funcionamiento del botón de submit. Pusimos en funcionamiento de las bajas lógicas de logros. Terminamos las validaciones de logros._

**¿Qué problemas tuvimos?**

_Conservación de las proporciones de una foto al modificar su tamaño. Errores para subir el sistema a Heroku._

**¿Qué haremos mañana?**

_Agregar comentarios a seeds.rb. Encontrar la forma de que las imágenes conserven su proporcionalidad al modificarles el tamaño. Agregar ventana de confirmación para el borrado de un logro y el cerrado de sesión. Mejorar vistas de: layout, edición y creación de logros. Subir el sistema a Heroku._

##Día 9 (10/11)
**¿Qué hicimos hoy?**

_Agregamos la ciudad correspondiente a cada favor en detalle y listado. Modificamos el tamaño máximo por defecto de las imágenes, conservando su proporcionalidad. Re-implementamos el botón de Volver según las indicaciones de la API de Ruby. Agregamos numeración a los comentarios y les dimos un formato. Agregamos comentarios en el seed, los cuales se agregarán por defecto al primer favor de la tabla. Mejoramos las vistas de: layout, edición y creación de logros. Agregamos ventanas de confirmación para borrado de logro y cerrado de sesión. Subimos el sistema a Heroku._

**¿Qué problemas tuvimos?**

_Utilización de una imagen como fondo del layout. Errores varios con Heroku._

**¿Qué haremos mañana?**

_Presentar la Demo 1._

#Día 10 (11/11): DEMO 1
_______________________________________________________________________________________________________________
#Sprint 2
Scrum Master: Gonzalo Julián Poch

##Día 11 (12/11)

**¿Qué hicimos hoy?**

_Agregamos el mensaje de confirmación para el borrado de un logro. Agregamos la validación para que los usuarios deban ser mayores de 18 años._

**¿Qué problemas tuvimos?**

_Envío de mail para recuperar contraseña._

**¿Qué haremos mañana?**

_Agregar un botón en la pantalla principal que redirija al listado de logros. Terminar con las correcciones de las historias rechazadas._

##Día 12 (13/11)

**¿Qué hicimos hoy?**

_Se agregó el botón en la pantalla principal que redirige al listado de logros, cuando el usuario loggeado es administrador._

**¿Qué problemas tuvimos?**

_Actividades de mayor prioridad impidieron grandes avances en cuestiones de codificación._

**¿Qué haremos mañana?**

_Terminar las correcciones de las historias rechazadas._

##Día 13 (14/11)

**¿Qué hicimos hoy?**

_Corrección de validación de logro. Introducción de una barra de menú lateral. Inicio de la historia de usuario relacionada a la compra de puntos. Acondicionar los modelos de favores a sus relaciones con usuarios, reseñas y comentarios. Agregar funcionalidad a la barra lateral. Formular la solicitud de un nuevo favor._

**¿Qué problemas tuvimos?**

_Rendimiento de una de las pcs. Manejo de Bootstrap. Problemas con la configuración de envíos de mails. El Scrum Master modificó una migración y generó grandes inconvenientes._

**¿Qué haremos mañana?**

_Acondicionar los modelos de favores a sus relaciones con usuarios, reseñas y comentarios. Agregar funcionalidad a la barra lateral. Formular la solicitud de un nuevo favor. Continuar con las validaciones y modificaciones de historias del Sprint 1._

##Día 14 (15/11)

**¿Qué hicimos hoy?**

_Límite de caracteres para título de favores, descripción y respuesta de comentarios. Funcionalidad y condicionamiento a la barra lateral. Generación del formulario de favor nuevo. Correción de errores en la denominación de los métodos ligados a la compra de puntos. Se agrega un botón en el formulario de compra que muestra detalles de la misma en el momento de consulta._

**¿Qué problemas tuvimos?**

_Solicitud de foto de favor. Utilizar las entradas del formulario de compra para modificar los datos locales._

**¿Qué haremos mañana?**

_Consultar por la solicitud de foto de favor. Acomodar la vista del formulario de nuevo favor. Seguir relacionando modelos de favor, usuario, comentario, logro. Consultar sobre la comunicación de las entradas (inputs) con los datos locales. Corregir el funcionamiento de los botones de 'Comprar' y 'Cancelar' en el formulario de compra._

##Día 15 (16/11)

**¿Qué hicimos hoy?**

_Historia de creación de favor finalizada. Mejorada la barra lateral. Relacionados favor, usuario, comentario. Configurar de forma exitosa el mailer. Modificar las vistas relacionadas con el registro y la sesión del usuario. Lógica adicional para el botón de Ver Compra. Se agrega funcionamiento al botón de Comprar y Cancelar._

**¿Qué problemas tuvimos?**

_Conceptos de CSS. Problemas con los links en los mails que envía el mailer._

**¿Qué haremos mañana?**

_Relacionar logro y usuario. Empezar la historia de eliminación de favor. Agregar tarjetas de prueba para casos en los que no se debe efectuar la compra. Terminar con la historia de modificación de datos del usuario y mejoras menores._

##Día 16 (17/11)

**¿Qué hicimos hoy?**

_Intento de modificación de formato de las tablas (colores). Se finalizó la historia de usuario ligada a la compra de puntos. Se estudió del código de devise del controller de registro de usuarios. Se agregó una ventana emergente que pide confirmación al momento de realizar la compra. Se agregaron notificaciones una vez efectuada la compra y se agregaron tarjetas de prueba para los casos en los que la compra no debe realizarse. Lógica adicional para el botón de Ver Compra. Se implementó cálculo del logro para usuario._

**¿Qué problemas tuvimos?**

_Las tablas no se corresponden con lo asignado en el código CSS. Consulta de dudas acerca del devise, entre otras._

**¿Qué haremos mañana?**

_Relacionar logro y usuario. Empezar la historia de eliminación de favor. Agregar tarjetas de prueba para casos en los que no se debe efectuar la compra. Terminar con la historia de modificación de datos del usuario y mejoras menores. Avanzar con eliminación de favor, búsqueda y filtrado._

##Día 17 (18/11)

**¿Qué hicimos hoy?**

_Historia de edición de favor iniciada y terminada. Avanzada la historia de eliminación de logro. Mayor acondicionamiento de la barra lateral. Cálculo de logro a usuario al comprar puntos y pedir favor. Agregado de campo "activo" a favor. Comienzo de generación de seed final para Demo 2 (incluirá logros asignados a los usuarios). Avances con eliminación de favor, búsqueda y filtrado. Finalizada la historia de edición de los datos de un usuario. Continuación con la recuperación de la clave. Corrección y finalización del registro de usuarios._

**¿Qué problemas tuvimos?**

_Problemas para sobrescribir registro por devise (cálculo de logro a usuario creado). Desconocimiento sobre el tipo de baja de favor (lógica o física). Desconocimiento de cómo realizar filtrados y búsquedas acumulativos. Problemática con los filtros hacia los links del Hotmail. Las tablas siguen sin corresponderse con lo implementado en el código CSS._

**¿Qué haremos mañana?**

_Seguir investigando sobreescritura de devise. Seguir armando seed. Finalizar historia de eliminación de favor. Avanzar con búsqueda y filtrado. Empezar con la codificación para el ofrecimiento del favor. Seguir mejorando el sitio con algunos features._

##Día 18 (19/11)

**¿Qué hicimos hoy?**

_Se avanzó con la implementación del filtrado de favores. Se agregaron los campos de búsqueda como también los botones correspondientes._

**¿Qué problemas tuvimos?**

_Desconocimiento de cómo realizar búsquedas por dos criterios. Al cambiar el formato de los favores de tabla a contenedor, la barra lateral se desplaza a un lugar indeseado._

**¿Qué haremos mañana?**

_Terminar de implementar la búsqueda correctamente. Ver cómo funciona la gema para contar visitas._

##Día 19 (20/11)

**¿Qué hicimos hoy?**

_Se finalizó la implementación del filtrado de favores. Se corrigió un problema que hacía que los favores sin foto no mostraran la imagen por defecto. Se agregó un botón que permite reiniciar la búsqueda._

**¿Qué problemas tuvimos?**

_Imposibilidad de usar una gema para contar visitas adecuadamente._

**¿Qué haremos mañana?**

_Preguntar cómo implementar el orden por visitas. Agregar mensajes de error para filtrados incorrectos._


##Día 20 (21/11)

**¿Qué hicimos hoy?**

_Implementación de la vista del perfil de usuario. Agregado de ícono (favicon) a la página. Finalización de la historia de eliminación de favor. Implementación de un seed estándar. Finalizada la asignación de logro a usuario. Se agregaron mensajes de error para filtrados incorrectos. Se añadió una barra lateral izquierda para contener el filtrado y el orden. Se implementó el orden por visitas y se agregó a las vistas de los favores su cantidad de visitas correspondientes. Mejoras menores en las vistas._

**¿Qué problemas tuvimos?**

_Devise. Problemas con la implementación del ofrecimiento de un usuario._

**¿Qué haremos mañana?**

_Mejorar algunas vistas. Realizar algunas pruebas de regresión. Generar una vista de bienvenida. Investigación para terminar con la historia restante y continuación de features de la página._

##Día 21 (22/11)


**¿Qué hicimos hoy?**

_Se mejoró la vista del listado de favores, disponiéndolos en un contenedor simple con fondo blanco y borde negro. Se eliminaron botones sin utilidad de la barra lateral derecha. Generación de pantalla de bienvenida y de vista de perfil de usuario. Modificación de la vistas para que sigan una lógica común._

**¿Qué problemas tuvimos?**

_Imposibilidad de usar una gema para contar visitas adecuadamente. Diseño de bienvenida, ocultar parte del layout en una vista._

**¿Qué haremos mañana?**

_Mejorar vista de perfil de usuario. Tratar de acomodar la pantalla de bienvenida. Empezar con la historia restante del Sprint 2 (Ofrecimientos de usuario)._

##Día 22 (23/11)

**¿Qué hicimos hoy?**

_Comienzo con la historia de Ofrecimiento de usuarios y consulta de errores con los profesores de la cátedra. Finalizada la vista de perfil de usuario. Desistencia de pantalla de bienvenida (está fuera de los requerimientos). Prueba en producción._

**¿Qué problemas tuvimos?**

_Problemas con el pasaje de parámetros dentro de los métodos del controller. Carga de CSS en producción._

**¿Qué haremos mañana?**

_Consulta de ideas para mejorar la historia de ofrecimiento con el equipo y terminar su implementación. Mejoras menores al sitio. Carga final en Heroku._

##Día 23 (24/11)

**¿Qué hicimos hoy?**

_Se corrigió el link que se envía en el mail para recuperar la contraseña. Se implementó la vista del ofrecimiento junto con su eliminación. Mejoras en las vistas. Se cargó el sitio en Heroku._

**¿Qué problemas tuvimos?**

_Nada, somos buenísimos._

**¿Qué haremos mañana?**

_Presentar la Demo 2._

#Día 24 (25/11): DEMO 2
_______________________________________________________________________________________________________________
#Sprint 3
Scrum Master: Rocío Madou

##Día 25 (26/11)

**¿Qué hicimos hoy?**

_Terminamos las funcionalidades de ver los favores pedidos y la posibilidad de borrar un favor publicado por parte del administraor._

**¿Qué problemas tuvimos?**

_Desconocimiento del mal funcionamiento de devise en cuanto a la confirmación de la contraseña. Problema que imposibilita el borrado del primer logro de la lista._

**¿Qué haremos mañana?**

_Continuar investigando para corregir la historia rechazadaa._

##Día 26 (27/11)

**¿Qué hicimos hoy?**

_Agregamos el ID de cada usuario a las compras efectuadas para luego mostrar sus datos en el reporte. Además, comenzamos con la implementación de la historia de usuario correspondiente al reporte sobre ganancias._

**¿Qué problemas tuvimos?**

_Problemas al agregar una tabla en la vista, ya que la barra lateral derecha se desplaza inadecuadamente. _

**¿Qué haremos mañana?**

_Tratar de corregir el error de la barra lateral. Continuar con la implementación de los reportes y averiguar sobre cómo darle formato al timestamps._

##Día 27 (28/11)

**¿Qué hicimos hoy?**

_Empezamos y logramos terminar las historias correspondientes al agregado y respuesta a un comentario. Solucionamos el problema de comprobación de contraseña, que no era validado por devise. Corregimos el error que desplazaba la barra lateral. Agregamos campos para seleccionar fechas iniciales y finales. Agregamos fechas por defecto. Además agregamos los métodos correspondientes al modelo y al controlador para que el filtrado funcione adecuadamente._

**¿Qué problemas tuvimos?**

_Continúa la problemática con respecto al borrado del primer logro de la lista._

**¿Qué haremos mañana?**

_Agregar validaciones en los filtrados. Comenzar con las historias para la elección del candidato correspondiente a la resolución de la gauchada._

##Día 28 (29/11)

**¿Qué hicimos hoy?**

_Agregamos validaciones de fechas máximas y mínimas en los filtrados. Agregamos los valores totales correspondientes al período ingresado. Agregamos un botón para reiniciar búsqueda. Agregamos un botón para redirigir hacia los reportes en la barrera lateral de Administrador. Agregamos el reporte que muestra un ranking de usuarios (junto con sus datos) ordenados de manera descendente._

**¿Qué problemas tuvimos?**

_Problemas en el filtrado de las gauchadas que serán mostradas para cada historia respectivamente. Continúa la imposibilidad de borrar el primer logro de la lista._

**¿Qué haremos mañana?**

_Consultar acerca de las problemáticas surgidas. Terminar con las historias basadas en la vista de los ofrecimientos propios._

##Día 29 (30/11)

**¿Qué hicimos hoy?**

_Consultamos la resolución de las problemáticas especificadas en el día 28. Continuamos con las historias de usuarios basadas en los ofrecimientos. Arreglamos el problema de validación de logro. Comenzamos la historia del favor y avanzamos en ella._

**¿Qué problemas tuvimos?**

_Funcionamiento de lo descrito anteriormente sin poder ser probado, ni agregado el botón de ver reseña, por dependencias funcionales. Conflictos en la implementación por código programado anteriormente sin un propósito específico._

**¿Qué haremos mañana?**

_Continuar con la implementación de las historias restantes. En caso de presentar dudas, hacer consulta en clase._

##Día 30 (1/12)

**¿Qué hicimos hoy?**

_Modificamos algunas vistas con el objetivo de mejorar su apariencia._

**¿Qué problemas tuvimos?**

_Problemas con la implementación de la última historia. Mal funcionamiento de una ruta, cuyo destino es el método post._

**¿Qué haremos mañana?**

_Consultar una solución para el manejo de rutas. Comenzar con la historia de elección de un ofrecimiento._

##Día 29 (2/12)

**¿Qué hicimos hoy?**

_Consultamos dudas acerca del tema de clase rutas. Comenzamos con la historia correspondiente a la elección de un candidato que se ofreció._

**¿Qué problemas tuvimos?**

_La correlación de los datos de cada base de datos local no era correcta, lo que llevaba a la aparición de errores._

**¿Qué haremos mañana?**

_Terminar la historia de la elección del candidato y verificar que todas las funcionalidades actúen según corresponde._


##Día 31 (3/12)

**¿Qué hicimos hoy?**

_Agregamos el botón para ver la reseña una vez terminado el favor. Modificamos la vista de los comentarios._

**¿Qué problemas tuvimos?**

_Problemas en el funcionamiento de un cartel de confirmación que no aparecía._

**¿Qué haremos mañana?**

_Terminar detalles de vistas del show de favor y probar todo el ciclo desde que se pide el favor hasta que se termina y se ve terminado._

##Día 32 (4/12)

**¿Qué hicimos hoy?**

_Arreglamos el problema con el modal. Terminamos de agregar todos los componentes necesarios en cada vista junto con sus comprobaciones. Comprobamos que el ciclo del favor funciona correctamente._

**¿Qué problemas tuvimos?**

_Problemas con el show de perfil que siempre mostraba los datos del usuario logueado, no siendo eso lo que se buscaba._

**¿Qué haremos mañana?**

_Subir el proyecto al entorno de producción._

##Día 33 (5/12)

**¿Qué hicimos hoy?**

_Se cargó el sitio en Heroku._

**¿Qué problemas tuvimos?**

_Modificación indeseada de las vistas el subir el sitio._

**¿Qué haremos mañana?**

_Preparar la presentación de las instancias de modelos necesarias para la presentación final del proyecto._

##Día 34 (6/12)

**¿Qué hicimos hoy?**

_Preparamos el sitio para su presentación final._

**¿Qué problemas tuvimos?**

_Ninguno. Ya terminamos!_

**¿Qué haremos mañana?**

_Presentar la Demo 3._

#Día 35 (7/12): DEMO 3
_______________________________________________________________________________________________________________