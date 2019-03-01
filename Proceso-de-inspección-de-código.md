## Objetivo
Asegurarse que se realicen inspecciones de código completas para cada funcionalidad implementada.
***
## Pre-requisitos
Pull-Request de una funcionalidad terminada y previamente verificada por el desarrollador en el sistema de control de versiones elegido para el proyecto.
***
## Procedimiento


| Paso |   Descripción   | Áreas involucradas |
|------|:---------------:|--------------------|
|   1  | Asegurar el entendimiento de la funcionalidad implementada por parte del revisor. Esto incluye proveer al revisor de la documentación de diseño de la funcionalidad. |  PPQA |
| 2 | Crear una copia del [documento de inspección de código](https://docs.google.com/spreadsheets/d/1FuH0sB9KxrHh3-E6hvXoDBo6-_qhCwaMXf7jgqDkwEs/edit#gid=0) en la carpeta de drive del equipo | PPQA, MA |
| 3 | Busqueda de defectos por parte del revisor, buscando línea por línea para cada punto de la checklist.  | PPQA |
| 4 | Detallar los defectos encontrados en el documento de log de defectos del equipo, especificando la fáse en la que se inyecto el defecto, en la que se detectó y la fecha de detección. Si no existe un log de defectos del equipo, crear uno a partir de la [Plantilla de Log de Defectos](https://docs.google.com/spreadsheets/d/1_rzIJ3DPXmAcfCMgHVVub9xYch2hJDqSNzMPXoY672I/edit#gid=0)| PPQA |
| 5 | Por cada defecto, estimar el tiempo que tomará al desarrollador corregirlo, y registrarlo en el log de defectos. | PPQA |
| 6 | Para cada defecto, si la estimación es menor a 30 minutos, seguir al paso 7. Si la estimación es mayor a 30 minutos, seguir al paso 8 | PPQA |
|7| Si la estimación es menor a 30 minutos, se corrige el defecto en el momento, y el revisor verifica la correción | PPQA |
|8| Si la estimación es mayor a 30 minutos, se agrega la correción del defecto a las tareas por realizar del equipo y se reprioriza la work item list | PPQA |


***
## Salida
Formato de inspección de código para la funcionalidad.
Funcionalidad libre de defectos, o work item list actualizado y re-priorizado.
***
## Auditoría
Los miembros del equipo deberan de ser los revisores de sus compañeros.
***

## Dueño del proceso
Bernardo Laing
### Estado:
Dinámico
