## Objetivo
Asegurarse que se realicen inspecciones de código completas para cada funcionalidad implementada.
***
## Pre-requisitos
* Task terminada y previamente verificada por el desarrollador en el sistema de control de versiones elegido para el proyecto.
* [Log de defectos](https://docs.google.com/spreadsheets/d/1_rzIJ3DPXmAcfCMgHVVub9xYch2hJDqSNzMPXoY672I/edit#gid=0) presente en la carpeta de drive del equipo.
***
## Entrada
* Pull-Request de la funcionalidad desarrollada.
***
## Procedimiento


| Paso |   Descripción   | Áreas involucradas |
|------|:---------------:|--------------------|
|   1  | Asegurar el entendimiento de la funcionalidad implementada por parte del revisor. Esto incluye proveer al revisor de la documentación de diseño de la funcionalidad. |  PPQA |
| 2 | Busqueda de defectos por parte del revisor, buscando línea por línea para cada punto de la checklist. La checklist se encuentra en la [Plantilla de Log de Defectos](https://docs.google.com/spreadsheets/d/1_rzIJ3DPXmAcfCMgHVVub9xYch2hJDqSNzMPXoY672I/edit#gid=0). | PPQA |
| 3 | Detallar los defectos encontrados en el documento de log de defectos del equipo, especificando el tipo de defecto, la fase en la que se inyectó el defecto, en la que se detectó y la fecha de detección. Si se encontró un defecto que no es parte de ninguno de los tipos en la checklist, agregarlo a la checklist. | PPQA, PP, MA|
| 4 | Por cada defecto, estimar el tiempo que tomará al desarrollador corregirlo, y registrarlo en el log de defectos. | PPQA, PP |
| 5 | Agregar el número de cada defecto dentro del comentario de revisión de pull request. | PPQA |
| 6 | Para cada defecto, si la estimación es menor a 30 minutos, seguir al paso 7. Si la estimación es mayor a 30 minutos, seguir al paso 8. | PPQA, PP |
|7| Si la estimación es menor a 30 minutos, se corrige el defecto en el momento, y el revisor verifica la corrección. | PPQA , PP|
|8| Si la estimación es mayor a 30 minutos, se agrega la corrección del defecto a las tareas por realizar del equipo y se reprioriza la work item list. | PPQA, PP |


***
## Salida
* Log de defectos actualizado.
* Funcionalidad libre de defectos, o work item list actualizado y re-priorizado.
***
## Auditoría
* Los miembros del equipo deberan de ser los revisores de sus compañeros.
***

## Dueño del proceso
* Bernardo Laing
### Estado: 
Dinámico