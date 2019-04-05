## Objetivo
Asegurar que al planear un proyecto se tomen en cuenta todas las actividades necesarias para terminar en tiempo, costo y alcance.
***
## Pre-requisitos
* Requisitos obtenidos
* Tiempo acordado con el cliente para entregar el proyecto
* WBS de Requisitos y Gestión de Proyectos del equipo definido y actualizado
* Arquitectura inicial del proyecto definida
## Entrada del proceso
* WBS de Requisitos del equipo
* WBS de Gestión de Proyecto del equipo
* Requisitos del proyecto
***
## Procedimiento
| Paso |   Descripción   | Áreas involucradas |
|------|:---------------:|--------------------|
|1|Establecer la complejidad en agile points de cada requisito, usando y siguiendo los métodos de [planning poker](https://es.wikipedia.org/wiki/Planning_poker#Procedimiento) y/o [mass grid evaluation](https://www.jeremyjarrell.com/using-an-estimation-grid-to-improve-user-story-estimation/)|PP|
|2|Acordar los paquetes de trabajo del **WBS de Requisitos** que se van a hacer por cada requisito|PP|
|3|Calcular el tiempo total en el peor de los casos por requisito según los paquetes de trabajo acordados y los tiempos estimados en el **WBS de Requisitos**|PP|
|4|Identificar restricciones que puedan aumentar el esfuerzo y complejidad del proyecto a grandes rasgos ej. Desconocimiento del Framework a utilizar, disponibilidad de Stakeholders|PP|
|5|Agregar los ítems de trabajo necesarios para mitigar los riesgos identificados, incluyendo su tiempo estimado en el peor de los casos ej. Sesión de capacitación del Framework|PP|
|6|Priorizar los requisitos del proyecto y los ítems de trabajo de mitigación de riesgos con base en necesidad del cliente, dependecias y complejidad|PP|
|7|Agrupar los requisitos necesarios para validar la arquitectura del proyecto|PP|
|8|Agrupar los requisitos restantes en entregables potencialmente consumibles para el cliente de acuerdo a la prioridad del paso 6|PP|
|9|Repartir los items de trabajo de mitigación de riesgos en los entregables definidos dependiendo de su prioridad y dependencia|PP|
|10|Calcular la duración total de cada entregable |PP|
|11|Sumar a cada entregable el tiempo de gestión de proyecto correspondiente, estimado en el **WBS de Gestión Proyecto**|PP|
|12|Agregar el 30% al tiempo total de cada entregable|PP|
|13|Establecer presupuesto para cada entregable: horas de trabajo semanales y personas disponibles|PP|
|14|Hacer gantt de los entregables basado en el tiempo total entre presupuesto. Usar la herramienta de trabajo seleccionada por el equipo, ej. Coda, Excel, Paymo|PP|
|15|Verificar con el gantt de entregables que se puede cumplir con la fecha máxima de entrega acordada con el cliente, en dado caso de que esta exista|PP|
|16|Si de acuerdo al gantt de entregables, el proyecto no es realizable dentro del tiempo, renegociar el alcance, tiempo o el costo con el cliente|PP|                   

### Nota
Iterar sobre este proceso en caso de:
* Cambios de requisitos
* Cambios en el WBS
***
## Salida
* Gantt de entregables
* Work item list priorizado
* Riesgos y acciones definidas de mitigación
***
## Auditoría
* Área de Project Planning
***
## Dueño del proceso
* Andrés Raygadas
### Estado:
Controlado