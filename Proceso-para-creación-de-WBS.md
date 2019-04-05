## Objetivo
Tener un WBS que sirva como base para estimar la duración de cada elemento del trabajo y/o del proyecto
***
## Pre-requisitos
* Haber seleccionado y analizado un proyecto
* Métricas de complejidad establecidas para los elementos de trabajo. Ejemplo: *Agile Points, Function Points*

## Entrada del proceso
* Métricas de complejidad. Ejemplo: *Agile Points, Function Points*
* Requerimientos del proyecto.

***
## Procedimiento


|Paso|Descripción|Áreas involucradas|
|---|--|--|
|1| [Nivel 1] Identificar las áreas del proyecto críticas. **Nota**: Un equipo de trabajo debe tener al menos WBS de dos áreas: **WBS de Requisitos y WBS de Gestión de Proyectos**|PP|    
|2| [Nivel 2] Desglosar el área en componentes o entregables| PP |
|3| [Nivel 3] Fragmentar e identificar los paquetes necesarios para completar un componente o entregable |PP|
|3.1| Repetir PASO 3 para cada componente |PP|
|4| Construir en (*por ejemplo [draw.io](https://www.draw.io)*) un diagrama considerando los tres niveles anteriores en una estructura jerárquica y guardarlo en la herramienta de trabajo del equipo (*por ejemplo Drive*). **Nota:** Ver [Ejemplo de WBS de requisitos](https://github.com/97joaquinhr/Percept/wiki/Proceso-para-creación-de-WBS#ejemplo-de-wbs-de-requisitos)|PP|
|5| Crear un documento en la herramienta de trabajo del equipo (*por ejemplo Drive*) para mantener un control de las estimaciones.|PP|
|6| En el documento, crear una matriz para cada área (Nivel 1) del WBS con: métricas de complejidad vs paquetes de trabajo (Nivel 3) por componente o entregable (Nivel 2). **Nota:** Los paquetes de trabajo pueden ser de complejidad única, por ejemplo: *juntas diarias*. **Nota:** Ver [Ejemplo de matriz para el WBS de Requisitos](https://github.com/97joaquinhr/Percept/wiki/Proceso-para-creación-de-WBS#ejemplo-de-matriz-para-el-wbs-de-requisitos) |PP|
|7| En equipo, acordar los tiempos mínimos y máximos para completar un paquete de trabajo (Nivel 3) con x complejidad y llenar la matriz|PP|
|8| Iterar el PASO 7 hasta la complejidad n |PP|
|9| Repetir desde PASO 7 para cada paquete de trabajo (Nivel 3)|PP|
|10| Estimar el tiempo total mínimo y máximo por complejidad|PP|

### Ejemplo de WBS de Requisitos
![WBS Ejemplo](https://drive.google.com/uc?export=view&id=1m7cG6d_gNC85zuInqY3o4fpUqj2TCbQr)

### Ejemplo de matriz para el WBS de Requisitos
![WBS Ejemplo](https://drive.google.com/uc?export=view&id=1jeK8hblR-yDvO8VW-SjnI6ipm04WpFS4)

***
## Salida
* Diagrama WBS
* Documento con estimaciones de paquetes de trabajo

***
## Auditoría
* **Equipos**: PP
* **General**: SEPG de PP
***

## Dueño del proceso
* Martín Helmut
* Andrés Raygadas
* Óscar Lerma