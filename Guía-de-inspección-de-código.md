## Objetivo
Asegurar que el código implementado por los miembros de Percept cumple con los estándares especificados por cada equipo.
***
## Pre-requisitos
* Task terminada y previamente verificada por el desarrollador en el sistema de control de versiones elegido para el proyecto.
* [Log de defectos](https://docs.google.com/spreadsheets/d/1_rzIJ3DPXmAcfCMgHVVub9xYch2hJDqSNzMPXoY672I/edit#gid=0) en donde registrar las incidencias.

## Posibles entradas
* Pull-Request de la funcionalidad desarrollada.
* Solicitud de revisión por parte de un miembro del equipo.
***
## Procedimiento

Los siguientes pasos son sugeridos para las inspecciones de código en todos los equipos.

| Pasos sugeridos|   Descripción   | Áreas involucradas |
|------|:---------------:|--------------------|
|   1  | Asegurar el entendimiento de la funcionalidad implementada por parte del revisor. Esto incluye proveer al revisor de la documentación de diseño de la funcionalidad. |  PPQA |
| 2 | Búsqueda de defectos por parte del revisor, buscando línea por línea para cada punto de la checklist. La checklist se puede encontrar en la bitácora de defectos del equipo o en otro documento. | PPQA |
| 3 | Detallar los defectos encontrados en el documento de log de defectos del equipo, especificando el tipo de defecto, la fase en la que se inyectó el defecto, en la que se detectó y la fecha de detección. Si se encontró un defecto que no es parte de ninguno de los tipos en la checklist, agregarlo a la checklist. | PPQA, PP, MA|
| 4 | Por cada defecto, estimar el tiempo que tomará al desarrollador corregirlo, y registrarlo en el log de defectos. | PPQA, PP |
| 5 | Informar al desarrollador de los defectos encontrados, por ejemplo, agregando el número de cada defecto dentro del comentario de revisión de pull request. | PPQA |
| 6 | Para cada defecto, si la estimación es menor a 30 minutos, seguir al paso 7. Si la estimación es mayor a 30 minutos, seguir al paso 8. | PPQA, PP |
|7| Si la estimación es menor a 30 minutos, se corrige el defecto en el momento, y el revisor verifica la corrección. | PPQA , PP|
|8| Si la estimación es mayor a 30 minutos, se agrega la corrección del defecto a las tareas por realizar del equipo y se reprioriza la work item list. | PPQA, PP |


***
## Posibles salidas
* Log de defectos actualizado.
* Funcionalidad libre de defectos, o work item list actualizado y re-priorizado.
***
## Posible Auditoría
* Auditor de PPQA
***
## Responsable
* Bernardo Laing
### Estado: 
Controlado