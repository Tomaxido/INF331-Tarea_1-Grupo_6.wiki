## Descripción General del problema
Una productora local nos ha solicitado una aplicación sencilla para gestionar las entradas de sus micro-eventos. Nos piden algo práctico y funcional que les permita cargar eventos, vender y devolver entradas, y ver un resumen claro de lo que viene y de lo que ya está agotado. La aplicación debe ser simple de operar y estar protegida por un inicio de sesión básico.


## Preguntas de Verificación y Validación
1. ¿Cómo especificarías mejor el requerimiento? (Validación)
Primero, es importante pensar en cuál es el objetivo de negocio. De este modo definimos que la productora quiere gestionar eventos pequeños (charlas/ talleres/ shows), registrar sus ventas/devoluciones y ver un resumen simple.

Una vez teniendo esto en mente, pasamos a la pregunta clave:
 
> ¿Estamos resolviendo el problema correcto? (Validación)

Hacernos esta pregunta nos sirvió para poder detectar los posibles problemas en la especificación de los requisitos de la productora y, asegurar que el programa haga lo que el usuario espera que haga. Así, se especificó cada requisito, acotando el alcance con restricciones y detalles que nos permitieron establecer requerimientos mucho más claros, completos y adaptados a la realidad de la productora:

* **Interfaz**: Todo se mostrará por consola sin interfaz gráfica.

* **Autenticación básica**: El acceso será mediante un usuario administrador con nombre de usuario y contraseña definidos en variables.

* **CRUD de los eventos**: Se considerará que cada evento tiene los siguientes campos: `nombre`, `descripción`, `fecha (DD/MM/YYYY HH:MM)`, `categoría`, `precio` y `cupos`. Donde los cupos deben ser un valor entero **mayor o igual a 0**. Además, para que haya unicidad, se definió la siguiente clave compuesta: `(nombre, fecha, categoría)`. De esta manera, no se permitirá que haya dos eventos que tengan esta misma combinación.

* **Venta y devolución de entradas**:
  * Cuando se venden entradas, `cupos` disminuye y no puede ser menor a 0.
  * Cuando se devuelven entradas, `cupos` aumenta y **no puede exceder el valor máximo histórico** de los cupos definidos al momento de crear/editar el evento (se guarda la cantidad `cupos_max` por cada evento).

* **Filtros de búsqueda**: Se permitirá filtrar la búsqueda por `nombre `(substring, case-insensitive), por `fecha` exacta y por `categoría` exacta. No se incluirán filtros de búsqueda avanzados.

* **Reportes on-demand**: Al seleccionar la opción "**Generar reporte**", se mostrará:
  1. El total de eventos registrados.
  2. La suma de los cupos disponibles en todos los eventos.
  3. Cantidad de eventos agotados (`cupos == 0`).

* **Logs de operaciones**: Estos estarán en el archivo `app.log`.

* **Persistencia simulada**: Se utilizarán listas y diccionarios en memoria.

Con estos nuevos requerimientos, podemos crear una herramienta práctica y simple de operar en Python, que se ajusta a la realidad del cliente (la productora). De esta manera, al comparar lo que se pedía inicialmente con la realidad del problema a resolver, es que validamos los nuevos requisitos, asegurando que lo que haga el sistema tenga sentido y sea lo esperado para la productora.

2. ¿Cómo asegurar que el programa cumpla el requerimiento? (Verificación)
Para asegurar que el programa cumpla los requerimientos, **debemos verificarlos**. La verificación consiste en asegurarse de que el software cumple con los requisitos especificados. Es por esto que debemos confirmar que la aplicación a lo definido en su diseño y documentación. Así, nos hicimos la siguiente pregunta clave:

> ¿Estamos resolviendo correctamente el problema?

De esta manera, llegamos a la conclusión de que debemos comparar el comportamiento del programa con la especificación realizada anteriormente, paso a paso, es decir, con las restricciones, logs y ejecutando pruebas. 

Para esto, se enlistan los siguientes criterios verificables:
* No se puede crear un evento con `(nombre, fecha, categoría)` existente.
* Los filtros devuelven exactamente los `eventos` que **cumplen el criterio** de búsqueda.
* Se permitirán ventas solo si `cupos > 0` y devoluciones sin superar `cupos_max`.
* El reporte muestra tres métricas correctas con datos de prueba.
* Solo el usuario autenticado puede hacer cambios (CRUs/ventas/devoluciones).
* Se generan logs por cada operación significativa.








