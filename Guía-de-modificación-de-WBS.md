## Objetivo
Asegurar que las estimaciones de tiempo para los diferentes paquetes de trabajo en cada equipo sean más acertadas.

***
## Posibles Pre-requisitos
* Datos de costos previos de requisitos.
* WBS previamente definido.
***

## Posible entrada del proceso
* Bitácora de tiempo actualizada.
* Fecha pre-establecida de actualización
* Fin de iteración
***

## Posible Procedimiento

| Paso |   Descripción   |Áreas involucradas |
|------|:---------------:|-------------------|
|1| Promediar los tiempos totales (desde time-logs) de integrantes que hayan realizado requisitos del mismo tamaño, para obtener el costo promedio por tamaño de requisito. | PP |
|2|Comparar los costos de requisitos del WBS, con los medidos el paso anterior por tamaño.   | PP |
|3| Utilizar el 30% de los costos de requisitos previos del WBS, con 70% de los costos actuales (si aplicable), para estimar los costos nuevos de requisitos por tamaño. ` ej. Si se midio 2 horas totales por un requisito de 5 agile points, y en el WBS indica solo 1 hora por un requisito del mismo tamaño, la nueva estimación se calcularía como: 0.7*2 + 0.3*1 = 1.7 horas por requisito con un tamaño de 5 agile points.`  | PP |
|4| Actualizar el WBS con las estimaciones definidas en del paso anterior, siguiendo las recomendaciones de configuration management.  | PP |

***

## Posible Salida
* WBS actualizado.
* Estimación actualizada.

***

## Posible Auditoría
* Huitz Bolaños
* Auditor de PMC
* Auditor de PP

***

## Responsable
* Oscar Lerma
* Alejandro Ochoa

***

Estado:

Dinámico.
