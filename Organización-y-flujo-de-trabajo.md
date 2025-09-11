## Organización y Flujo de Trabajo

Para la realización de la tarea decidimos utilizar un **mini Git Flow** como flujo de trabajo. Esta es una versión simplificada de Git Flow, que nos permite mantener la organización sin complejidad innecesaria, separando la versión de producción de la de desarrollo. Esta fue sugerida por ChatGPT, pues no conocíamos mucho acerca de los flujos de trabajo.

Las ramas que se consideran en este flujo de trabajo son:
- `main`: Rama estable, siempre contiene la última versión funcional del proyecto.
- `develop`: Rama de integración donde se van uniendo los avances de las distintas funcionalidades.
- `feature/*`: Ramas temporales para desarrollar cada funcionalidad en forma aislada (ej: `feature/storage`, `feature/crud-eventos`).

De esta manera, cada integrante del equipo trabaja en su propia rama `feature/`, evitando sobrescribir el trabajo del otro. 
Cuando una funcionalidad está lista, se genera un **Pull Request (PR)** hacia la rama `develop`. El compañero revisa el código que hizo el otro y lo prueba manualmente antes de aprobar el merge.  

Finalmente, al terminar todas las funcionalidades, se valida la aplicación completa (pruebas integradas) y se hace el *merge* de la rama `develop` hacia la rama `main` junto con el tag de versión estable.

### Herramientas de colaboración utilizadas
- **Slack**: espacio de comunicación conectado al repositorio para recibir notificaciones de commits y PRs.
- **GitHub**: repositorio central, con manejo de ramas y PRs para la revisión de código.

***


## Evidencia

### Uso de Slack
Creación de espacio de trabajo en Slack

<img width="1316" height="645" alt="image" src="https://github.com/user-attachments/assets/7919f8f3-4e29-4784-95e2-06ac069a4401" />

Pull request en Slack

<img width="971" height="644" alt="image" src="https://github.com/user-attachments/assets/6cb9098d-b6fa-4531-9cf3-2f1d85f292f7" />

Commits y merge en Slack

<img width="616" height="317" alt="image" src="https://github.com/user-attachments/assets/0183b931-e91c-4a40-b57c-d90073dc71e9" />

<img width="450" height="240" alt="image" src="https://github.com/user-attachments/assets/3179bc76-5575-4022-917f-8350aa352fab" />

### Uso de mini GitFlow

<img width="908" height="625" alt="image" src="https://github.com/user-attachments/assets/7e8b5e14-6df8-4928-a163-7ba2f0f631de" />

<img width="1089" height="667" alt="image" src="https://github.com/user-attachments/assets/b0559819-48de-4f4b-92ed-ae44ac4ba386" />


***


### Protección de ramas

Para garantizar la estabilidad del código, se aplicaron las siguientes reglas en GitHub:
* No se debe hacer push directo a la rama main ni develop.
* Se debe realizar Pull Request (PR) para fusionar los cambios en las main y develop.
* Antes de hacer Pull Request el feature que se quiere fusionar debe ser probado por el que lo realizó.
* Antes de aprobar los cambios el otro debe revisarlos.
* Antes de hacer aprobar los cambios, el otro compañero debe probar el feature.

***

### Manejo de Logs

Para asegurar trazabilidad y diagnóstico sin contaminar la consola, aplicamos la siguiente política de logging en el proyecto.

* **Niveles de log usados**
  Utilizamos los niveles estándar de Python: `DEBUG`, `INFO`, `WARNING`, `ERROR` y `CRITICAL`.

  * Operaciones correctas de negocio → `INFO` (altas, ediciones, ventas, devoluciones, guardados).
  * Validaciones que bloquean una acción → `WARNING` (duplicados, cupos en cero, devolución sobre tope).
  * Errores inesperados/excepciones → `ERROR` o `CRITICAL`.

* **Salida en consola (ruido mínimo)**
  La interfaz por consola muestra mensajes funcionales con `print()` (éxitos y errores amigables).
  *(Opcional)* Si activamos un `StreamHandler`, la consola sólo mostrará `WARNING` y superiores, para evitar ruido en desarrollo.

* **Archivo de logs**
  Todos los eventos (`INFO` y superiores) se persisten en **`app.log`** (raíz del proyecto).
  `app.log` está **ignorado en Git** para no versionar información operativa.

* **Librería utilizada**
  Se usa la librería estándar **`logging`** de Python con un `logger` llamado `event_cli`.

* **Formato de logs**
  Formato estructurado con fecha y nivel:

  ```
  %(asctime)s - %(levelname)s - %(message)s
  ```

  Ejemplos:

  ```
  2025-09-10 21:10:45,812 - INFO    - Evento creado: ('charla1','2025-02-20','charlas')
  2025-09-10 21:12:03,041 - WARNING - Venta rechazada (sin cupos): ('showX','2025-03-01','shows')
  2025-09-10 21:14:20,559 - ERROR   - Excepción al guardar data.json: [Errno 13] Permission denied
  ```

* **Buenas prácticas**

  * Mensaje corto, claro y accionable.
  * Incluir **contexto mínimo** (nombre/fecha/categoría del evento o la operación).
  * **No** registrar datos sensibles (contraseñas, tokens, PII).

### Implementación actual (resumen técnico)

* **Configuración**: `src/logging_conf.py`

  * `logger` = `event_cli`, nivel `INFO`.
  * `FileHandler` → `app.log` (UTF-8) con el formato indicado.
* **Uso**:

  * `events.py`: crear/editar/eliminar/duplicados.
  * `sales.py`: vender/devolver y restricciones.
  * `storage.py`: cargar/guardar.
  * `cli.py`: login y acciones del menú.

***

### Convenciones utilizadas para Commits y Ramas

Se utilizó el siguiente formato:

- `feat(feature): ...` nueva funcionalidad.
- `fix: ...` corrección de bug.
- `docs: ...` documentación.
- `chore: ...` tareas de mantenimiento (p. ej., logger, .gitignore).
- `refactor: ...` cambios internos sin alterar comportamiento.
- `test: ...` prueba.

***

### Problemas encontrados y como se solucionaron

Durante la ejecución se la tarea, aparecieron los siguiente problemas con sus respectivas soluciones:

* **Problemas menores del código**: al ir haciendo pruebas simples durante el desarrollo que fuimos solucionando estos pequeños problemas que encontramos sobre la marcha

Ej: Ingresar una opción inválida o no implementada
        elif op == -1:
            print("Opción inválida.")
        else:
            print(f"(skeleton/login) elegiste opción {op}, aún no implementada.")
            pause()

* **Integración de Github en Slack**: Como ninguno sabía ocupar Slack, si bien al principio añadir la integración con Github fue sencilla, nos dimos cuenta de que no estaba mostrando los commits de las ramas que no eran `main`. Para solucionar esto Tomás descubrió que al usar este comando: 

`/github subscribe Tomaxido/INF331-Tarea_1-Grupo_6 commits:*`

Se activaba que se pudieran ver los commits del resto de ramas.

* **Disponibilidad horaria**: Debido a que ambos estamos en feria y teníamos el primer Sprint, se nos dificultó en un principio coordinar bien las tareas que cada uno pudo hacer, pero una vez pasó el sprint pudimos definir bien eso y avanzar rápidamente con éxito.



