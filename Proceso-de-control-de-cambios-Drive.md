## Objetivo 
El objetivo de está página es describir el proceso que se seguirá para cambiar un documento o página en Drive.
***

## Pre-requisitos

* Tener la necesidad de cambiar un documento, no importa el tamaño del cambio.

***

## Procedimiento

1. Editar el documento.
2. Categorizar el cambió que se realizó:
    * **Cambio mínimo:** 
        * Se tiene que informar a 2 o ningún miembro del departamento. 
    * **Cambio mediano:**
        * Se tiene que informar de 3 a 8 miembros del departamento.
    * **Cambio grande:**
        * Se tiene que informar de 9 a 18 miembros del departamento.
3. Si el cambio es grande o mediano se clonará el documento para guardar la versión previa a la edición.
4. Se cambiará el nombre y el header del documento a la versión nueva:
    * Si lo que se cambió en el documento es un cambio mínimo se agregará uno al ultimo número. V1.0.X -> V1.0.(X+1) Por ejemplo: V1.0.0 -> V1.0.1.
    * Si lo que se cambió en el documento es un cambio mediano se agregará uno al número de en medio. V1.X.0 -> V1.(X+1).0 Por ejemplo: V1.0.0 -> V1.1.0.
    * Si lo que se cambió en el documento es un cambio grande se agregará uno al primer número. VX.0.0 -> V(X+1).0.0 Por ejemplo: V1.0.0 -> V2.0.0.
5. Si no está la tabla de control de cambios se agregará al documento.
6. Se agregará a la tabla de control de cambios (que se encontrará hasta abajo del documento) los datos necesarios. Favor de seguir la siguiente guía: [Guía para control de cambios Drive](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-para-control-de-cambios-Drive)
7. Si el cambio es grande o mediano, el que realizó el cambio tendrá que ir a la tabla de [Control de Cambios General](https://docs.google.com/spreadsheets/d/1pDO0yV2iiOeVVhRF3ZLzok8Xw1sP0Dew_Kr8Ew0Oqj4/edit#gid=0) para registrar la nueva versión y la versión previa. La versión previa es el documento del que se realizó un clon, y la versión nueva será la versión editada.
8. Se modificará la información correspondiente al documento cambiado:
    * **ID Documento:** Identificador único del documento. (No se debe cambiar)
    * **Nombre del documento:** Nombre asignado al documento.  
    * **Fecha de creación:** Fecha de creación del documento. (No se debe cambiar)
    * **Versión actual:** Versión actual funcional del documento. Nueva versión del documento.
    * **Link a versión actual:** URL a la versión actual funcional del documento.
    * **Versión previa:** Versión previa del documento editado.
    * **Link a versión previa:** URL a la versión previa del documento editado.
9. Se cerrará el documento.
10. Se cerrará la tabla de [Control de Cambios General](https://docs.google.com/spreadsheets/d/1pDO0yV2iiOeVVhRF3ZLzok8Xw1sP0Dew_Kr8Ew0Oqj4/edit#gid=0)

***

## Salida

Se realiza y se registra el cambio tanto en el documento editado como en la tabla de [Control de Cambios General](https://docs.google.com/spreadsheets/d/1pDO0yV2iiOeVVhRF3ZLzok8Xw1sP0Dew_Kr8Ew0Oqj4/edit#gid=0).

***

## Auditoría

Los miembros del Configuration Control Board que son parte de cada equipo tienen que encargarse de revisar que se estén siguiendo estos estándares, estos serán auditados por Configuration Manager para ver si están siguiendo los estándares de cambios.

***

## Dueño del proceso

**Jorge Niño - Configuration Manager**