#Sprint 1
Scrum Master: Iván Krasowski Bissio
##Día 1 (2/11)
**¿Qué hicimos hoy?**

Rocío: _Definí los modelos de usuario y administrador con la nueva gema instalada (devise). Solucioné los errores surgidos por utilizar dicha gema. Y borré el modelo administrador, que es innecesario, reemplazándolo por un atributo boolean dentro del usuario._

Gonzalo: _Empecé la historia de ver el listado de logros. Agregué la def index en el controlador de logros. Implementé una parte de la vista del listado de logros. Agregué las gemas devise y bootstrap-sass._

Iván: _Empecé la historia de crear un nuevo logro. Definí el controlador y la vista de los logros. Formé una base para la vista del layout (pantalla general) y del new de logro._

**¿Qué problemas tuvimos?**

Rocío: _Desconocimiento de la implementación y funcionalidad de la gema devise. Problemas con GitHub._

Gonzalo: _No pude visualizar el resultado de lo realizado en el servidor local._

Iván: _Falta de experiencia con RoR: no tener claro cómo comenzar a trabajar con una historia._

**¿Qué haremos mañana?**

Rocío: _Definir parte de las vistas de inicio y cierre de sesión. Seguir investigando la gema. Seguir solucionando los atracos en GitHub._

Gonzalo: _Seguir con la historia de ver el listado de logros._

Iván: _Investigar y avanzar en el desarrollo de las vistas del layout (poco) y de logro nuevo._

##Día 2 (3/11)
**¿Qué hicimos hoy?**

Rocío: _Armé controladores para usuarios y aplicación. Definí la inicialización del puntaje del usuario en cero._

Gonzalo: _Implementé todo lo referido a la visualización de los logros, sin contemplar el correcto funcionamiento de los botones. Solucioné conflictos y logré ver el resultado de lo realizado en el servidor local._

Iván: _Busqué soluciones para las vistas del layout y la creación de un logro, y las implementé (no sé si es correcto mi trabajo); generé la vista para editar un logro._

**¿Qué problemas tuvimos?**

Rocío: _No sé cómo hacer el inicio de sesión._

Gonzalo: _Desconozco los pasos a seguir para que el botón de eliminar funcione adecuadamente. _

Iván: _No entiendo cómo aplicar Bootstrap ni donde ubicar los stylesheets. No entiendo bien cómo se comunica la vista con el controller; no sé si nuevas funciones se definen en el controller o en el model. No sé cómo manejar un problema de validación del rango de un logro creado/modificado. No puedo solucionar el error que aparece cuando intento ver mi vista de nuevo en el servidor. No veo claramente la diferencia entre edit y update. Etcétera._

**¿Qué haremos mañana?**

Rocío: _Preguntar sobre dudas. Empezar con la vista del inicio de sesión._

Gonzalo: _Consultar acerca del funcionamiento del botón de eliminar. Comenzar la historia de usuario que refiere a la visualización de los favores publicados. Añadir mejoras en lo que respecta al estilo e interfaz del sitio en general._

Iván: _Tratar de solucionar los problemas de hoy consultando. Si entiendo, escribir HTML y CSS para el layout y las vistas de new y edit; si no, seguir intentando aprender._

##Día 3 (4/11)
**¿Qué hicimos hoy?**

Rocío: _Trabajé con las vistas de las sesiones, añadiendo y modificando los atributos necesarios de los modelos._

Gonzalo: _Se añadieron mejoras en lo que respecta al estilo e interfaz del sitio en general. El botón de editar y el de eliminar fueron implementados correctamente. Se eliminó la gema bootstrap para añadir manualmente los archivos que permiten utilizar los recursos que la gema provee. Se modificó la base de datos por defecto (sqlite3) por la seleccionada para el desarrollo del sistema (PostgreSQL). Se comenzó con la historia de usuario que refiere a la visualización de los favores publicados._

Iván: _Avancé bastante con HTML y CSS; entendí más la relación MVC; modifiqué el motor de base de datos por defecto por PostgreSQL. Di estilo a los formularios de creación y modificación de logros; definí su funcionalidad, validaciones, etc (falta optimizar). Definí un header para el layout principal del sitio y le impuse un estilo (también puede mejorarse)._

**¿Qué problemas tuvimos?**

Rocío: _Se necesita mejorar la estética de la funcionalidad y seguir entendiendo la gema devise._

Gonzalo: _No puedo concretar la finalización de la historia de usuario hasta definir por completo la estética general del sitio._

Iván: _Muchos lenguajes de programación diferentes, en conjunto con un framework que sigo entendiendo. Siguen existiendo altercados con el manejo de GitHub._

**¿Qué haremos mañana?**

Rocío: _Terminar con la estética del registro e inicio de sesión de usuarios y trabajar con el cierre de sesión._

Gonzalo: _Continuar con la historia de usuario de visualización de los favores. Continuar con las mejoras en la estética del sitio._

Iván: _Intentar mejorar las vistas ya implementadas (incluido el layout). Avanzar hacia la historia de eliminación de logro._