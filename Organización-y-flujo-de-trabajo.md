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
