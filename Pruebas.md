## Estrategia de Pruebas

Tomamos un enfoque de pruebas incremental:

1. **Pruebas manuales unitarias por funcionalidad**  
   Cada rama `feature/` es probada manualmente por quien la desarrolla.  
   Ejemplo: en `feature/events`, se prueba individualmente la creación de eventos y la validación de duplicados.

2. **Pruebas cruzadas (cross-testing)**  
   Antes de aprobar un Pull Request, el otro integrante del equipo prueba la rama en su entorno local.  
   Esto asegura que no dependamos solo del autor para validar el cambio.

3. **Pruebas integradas**  
   Una vez que se fusionan todas las ramas en `develop`, realizamos pruebas manuales de la aplicación completa para verificar el correcto funcionamiento del flujo end-to-end (login, creación, edición, venta, reporte, etc.).

De esta forma, combinamos pruebas unitarias manuales por funcionalidad con validaciones integradas al final.


### Definición de pruebas

En base a los requerimientos definimos las siguientes pruebas:

| Id  | Acción                                     | Esperado                                              | Resultado Obtenido                                     | Fallo o Éxito |
|-----|--------------------------------------------|-------------------------------------------------------|--------------------------------------------------------|---------------|
| T01 | Crear evento único                         | Aparece al listar                            | Aparece al listar                             | Éxito         |
| T02 | Crear duplicado (misma (nombre,fecha,categoría)) | Rechazo con mensaje                                   | Rechazo con mensaje                                    | Éxito         |
| T03 | Editar cambiando a clave compuesta duplicada | Rechazo                                              | Rechazo                                               | Éxito         |
| T04 | Filtro por nombre "charla"                 | Solo nombres que contengan "charla"                   | Solo nombres que contengan "charla"                   | Éxito         |
| T05 | Filtro por fecha 2025-02-20                | Solo esa fecha                                        | Solo esa fecha                                        | Éxito         |
| T06 | Filtro por categoría "charlas"             | Solo esa categoría                                    | Solo esa categoría                                    | Éxito         |
| T07 | Vender con cupos>0                         | Disminuye en 1                                        | Disminuye en 1                                        | Éxito         |
| T08 | Vender con cupos=0                         | Rechazo                                               | Rechazo                                               | Éxito         |
| T09 | Devolver con cupos<cupos_max               | Aumenta en 1                                          | Aumenta en 1                                          | Éxito         |
| T10 | Devolver con cupos==cupos_max              | Rechazo                                               | Rechazo                                               | Éxito         |
| T11 | Reporte                                    | Total, suma de cupos y agotados correctos             | Total, suma de cupos y agotados correctos             | Éxito         |


***


### Preparación y ejecución de Pruebas

* **Ciclo de pruebas 1** (Primera ejecución de conjunto de pruebas):

Cada uno preparó sus casos de prueba, los cuales se probaron individualmente en el feature que programó del software.

* **Ciclo de pruebas 2** (Segunda ejecución de conjunto de pruebas):

Cada uno preparó sus casos de prueba para probar el feature del otro.

***

### Evidencia pruebas

Los detalles de la evidencia de las pruebas se encuentran en los PR (estos contienen pantallazos de lo probado para verificar que está todo en orden).

<img width="1299" height="648" alt="image" src="https://github.com/user-attachments/assets/cc719a8e-8b80-4521-a27f-d5c8f0bf4f69" />

***
### Greentest

* Ejecutamos un Ciclo de Pruebas en Greentest, se le envió invitación al profesor para formar parte del proyecto como miembro a su correo: oscar.reyes@usm.cl

<img width="1919" height="990" alt="image" src="https://github.com/user-attachments/assets/832dc376-1de1-4886-b220-2590f56d73e9" />
<img width="457" height="486" alt="image" src="https://github.com/user-attachments/assets/f8fc59b3-ca5a-4400-9a94-dab79b010809" />

* Panel con las pruebas realizadas:
<img width="1919" height="988" alt="image" src="https://github.com/user-attachments/assets/76a29cb9-a69b-4530-b75b-3862ffa7aeda" />

* Todas las pruebas resultaron exitosas, se adjuntó en el comentario de cada prueba la evidencia.
<img width="763" height="625" alt="image" src="https://github.com/user-attachments/assets/372338b7-6762-4252-a5a2-277ce2dcd96b" />
