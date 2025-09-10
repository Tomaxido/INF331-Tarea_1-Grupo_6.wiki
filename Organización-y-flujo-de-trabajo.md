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

## Evidencia

Creación de espacio de trabajo en Slack

<img width="1316" height="645" alt="image" src="https://github.com/user-attachments/assets/7919f8f3-4e29-4784-95e2-06ac069a4401" />

Pull request en Slack

<img width="971" height="644" alt="image" src="https://github.com/user-attachments/assets/6cb9098d-b6fa-4531-9cf3-2f1d85f292f7" />

Commits y merge en Slack

<img width="616" height="317" alt="image" src="https://github.com/user-attachments/assets/0183b931-e91c-4a40-b57c-d90073dc71e9" />

<img width="450" height="240" alt="image" src="https://github.com/user-attachments/assets/3179bc76-5575-4022-917f-8350aa352fab" />

