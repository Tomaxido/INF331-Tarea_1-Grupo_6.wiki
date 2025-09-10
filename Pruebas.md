## Estrategia de Pruebas

Nuestro enfoque de pruebas ha sido incremental:

1. **Pruebas manuales unitarias por funcionalidad**  
   Cada rama `feature/` es probada manualmente por quien la desarrolla.  
   Ejemplo: en `feature/events`, se prueba individualmente la creación de eventos y la validación de duplicados.

2. **Pruebas cruzadas (cross-testing)**  
   Antes de aprobar un Pull Request, el otro integrante del equipo prueba la rama en su entorno local.  
   Esto asegura que no dependamos solo del autor para validar el cambio.

3. **Pruebas integradas**  
   Una vez que se fusionan todas las ramas en `develop`, realizamos pruebas manuales de la aplicación completa para verificar el correcto funcionamiento del flujo end-to-end (login, creación, edición, venta, reporte, etc.).

De esta forma, combinamos pruebas unitarias manuales por funcionalidad con validaciones integradas al final.
