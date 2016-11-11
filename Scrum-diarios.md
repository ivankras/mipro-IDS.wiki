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

_Armamos controladores para usuarios y aplicación. Definimos la inicialización del puntaje del usuario en cero. Implementamos todo lo referido a la visualización de los logros, sin contemplar el correcto funcionamiento de los botones. Solucionamos conflictos y logramos ver el resultado de lo realizado en el servidor local. Buscamos soluciones para las vistas del layout y la creación de un logro, y las implementamos (no sé si es correcto mi trabajo); generé la vista para editar un logro._

**¿Qué problemas tuvimos?**

_No sabemos cómo hacer el inicio de sesión. Desconocemos los pasos a seguir para que el botón de eliminar funcione adecuadamente. No entendemos cómo aplicar Bootstrap ni dónde ubicar los stylesheets. No entendemos bien cómo se comunica la vista con el controller; no sabemos si nuevas funciones se definen en el controller o en el model. No sabemos cómo manejar un problema de validación del rango de un logro creado/modificado. No podemos solucionar el error que aparece cuando intentamos ver la vista de "nuevo logro" en el servidor. No vemos claramente la diferencia entre edit y update. Etcétera._

**¿Qué haremos mañana?**

_Preguntar sobre dudas. Empezar con la vista del inicio de sesión. Consultar acerca del funcionamiento del botón de eliminar. Comenzar la historia de usuario que refiere a la visualización de los favores publicados. Añadir mejoras en lo que respecta al estilo e interfaz del sitio en general. Tratar de solucionar los problemas de hoy consultando. Escribir HTML y CSS para el layout y las vistas de new y edit._

##Día 3 (4/11)
**¿Qué hicimos hoy?**

_Trabajamos con las vistas de las sesiones, añadiendo y modificando los atributos necesarios de los modelos. Se añadieron mejoras en lo que respecta al estilo e interfaz del sitio en general. El botón de editar y el de eliminar fueron implementados correctamente. Se eliminó la gema bootstrap para añadir manualmente los archivos que permiten utilizar los recursos que la gema provee. Se modificó la base de datos por defecto (sqlite3) por la seleccionada para el desarrollo del sistema (PostgreSQL). Se comenzó con la historia de usuario que refiere a la visualización de los favores publicados. Avanzamos bastante con HTML y CSS; entendimos más la relación MVC; modificamos el motor de base de datos por defecto por PostgreSQL. Dimos estilo a los formularios de creación y modificación de logros; definimos su funcionalidad, validaciones, etc (falta optimizar). Definimos un header para el layout principal del sitio y le impusimos un estilo (también puede mejorarse)._

**¿Qué problemas tuvimos?**

_Se necesita mejorar la estética de las historias relativas a las sesiones y seguir entendiendo la gema devise. No podemos concretar la finalización de la historia de usuario hasta definir por completo la estética general del sitio. Muchos lenguajes de programación diferentes, en conjunto con un framework que seguimos intentando entender. Siguen existiendo altercados con el manejo de GitHub._

**¿Qué haremos mañana?**

_Terminar con la estética del registro e inicio de sesión de usuarios y trabajar con el cierre de sesión. Continuar con la historia de usuario de visualización de los favores. Continuar con las mejoras en la estética del sitio en general. Avanzar hacia la historia de eliminación de logro._

##Día 4 (5/11)
**¿Qué hicimos hoy?**

_Arreglos menores. No avanzamos._

**¿Qué problemas tuvimos?**

_Tuvimos que resolver otras actividades con una prioridad mayor, que nos ocuparon tiempo y energía._

**¿Qué haremos mañana?**

_Aquello esperado en un comienzo para el día de hoy_

##Día 5 (6/11)
**¿Qué hicimos hoy?**

_Avanzamos con la visualización del listado de favores y sus respectivos detalles. Agregamos el campo sexo al modelo del usuario._

**¿Qué problemas tuvimos?**

_No sabemos cómo modificar el huso horario del timestamps. Funcionamiento del archivo .gitignore_

**¿Qué haremos mañana?**

_Botones de inicio y cierre de sesión. Indagar más acerca del timestamps. Modificar las imágenes, colocando las correctas en su lugar. Verificar si es correcto agregar el nombre de usuario en el detalle de cada favor según la especificación del software. Continuar con las mejoras en la estética del sitio en general. Avanzar hacia la historia de eliminación de logro._

##Día 6 (7/11)
**¿Qué hicimos hoy?**

_El botón de inicio/cierre de sesión. Cambio de imágenes y zona horaria en timestamps. Avance en las validaciones de create y update de logro. Generación de código en destroy de logro._

**¿Qué problemas tuvimos?**

_No podemos personalizar la posición del botón y el color del link de inicio/cierre sesión. Problemas con GitHub. Las validaciones de logro no tiran más error, pero no funcionan correctamente._

**¿Qué haremos mañana?**

_Ver por qué no anda el sign up. Ver por qué no andan las validaciones de logro. Mejorar vistas. Verificar si es correcto agregar el nombre de usuario en el detalle de cada favor según la especificación del software (pendiente desde día 5)._

##Día 7 (8/11)
**¿Qué hicimos hoy?**

_Se agregó el botón de "Nuevo logro" al listado de logros. Se dio por finalizada la historia de usuario ligada al listado de logros. Se corrigió la vista del listado y detalle de favores para que cada favor solicitado se muestre junto a su imagen correspondiente. Se agregó un límite de 140 caracteres para la descripción de cada favor en la vista correspondiente al listado de favores (la descripción puede leerse en su totalidad ingresando al detalle de cada favor). Se acomodó (en vista y funcionalidad) el botón de inicio/cierre sesión y se añadió el botón de "Registrate". Se comprobó el buen funcionamiento del proceso de registro de un usuario._

**¿Qué problemas tuvimos?**

_No encontramos la forma correcta de añadir el nombre del usuario correspondiente a cada favor publicado. Conversión de lenguaje al pasar un helper a partial._

**¿Qué haremos mañana?**

_Definir funcionamiento del botón de Comentarios. Buscar alternativas para que cada favor muestre al usuario que lo solicita. Finalizar todo lo correspondiente a vistas de registro, inicio y cierre de sesión. Solucionar validaciones de logro (consultar). Ver por qué en el listado de logros se siguen viendo los borrados. Comenzar el proceso de subida del sistema a Heroku._

##Día 8 (9/11)
**¿Qué hicimos hoy?**

_Añadimos el nombre de usuario correspondiente a cada favor publicado. Agregamos los comentarios, cambiando la estética de la visualización de cada favor. Agregamos un botón "Ofrecerme". Mejoramiento de las vistas de: registro, inicio de sesión.  Informe por :success. Normal funcionamiento del botón de submit. Puesta en funcionamiento de las bajas lógicas de logros. Validaciones de logros terminadas._

**¿Qué problemas tuvimos?**

_No encontramos la forma de que las imágenes conserven su proporcionalidad al modificarles el tamaño. No podemos subir el sistema a Heroku por errores._

**¿Qué haremos mañana?**

_Agregar comentarios a seeds.rb. Encontrar la forma de que las imágenes conserven su proporcionalidad al modificarles el tamaño. Agregar ventana de confirmación para el borrado de un logro y el cerrado de sesión. Mejorar vistas de: layout, edición y creación de logros. Subir el sistema a Heroku._

##Día 9 (10/11)
**¿Qué hicimos hoy?**

_Agrego ciudad correspondiente a cada favor en detalle y listado. Modifico el tamaño máximo por defecto de las imágenes, conservando su proporcionalidad. Re-implemento el botón de Volver según las indicaciones de la API de Ruby. Agrego numeración a los comentarios y les doy un formato. Agrego comentarios en el seed, los cuales se agregaran por defecto al primer favor de la tabla. Vistas mejoradas de: layout, edición y creación de logros. Ventanas de confirmación para borrado de logro y cerrado de sesión agregadas. Sistema subido a Heroku._

**¿Qué problemas tuvimos?**

_Utilización de una imagen como fondo del layout. Errores varios con Heroku._

**¿Qué haremos mañana?**

_Presentación de la Demo 1_

#Día 10 (11/11): DEMO 1