## Objetivo
Dar a conocer al departamento el proceso que se debe de seguir para que un elemento de trabajo dinámico pase a controlado y un elemento controlado a línea base.
***
## Pre-requisitos
* Revisar [Políticas de identificación de elementos de configuración](https://github.com/97joaquinhr/Percept/wiki/Pol%C3%ADticas-de-identificaci%C3%B3n-de-elementos-de-configuraci%C3%B3n)

## Entrada
* Elemento de trabajo que requiera estar bajo gestión de la configuración. 

***
## Procedimiento

**Este proceso aplica a los elementos de trabajo que se identifiquen como elementos de configuración favor de leer las [Políticas de identificación de elementos de configuración](https://github.com/97joaquinhr/Percept/wiki/Pol%C3%ADticas-de-identificaci%C3%B3n-de-elementos-de-configuraci%C3%B3n).**

### Documentos en Drive
| Paso |   Descripción   | Áreas involucradas |
|------|:---------------:|--------------------|
|1|El enlace del documento que se quiera verificar se publicará en el canal de Slack  #drive. Si el documento que se quiere verificar concierne a un equipo se compartirá en el canal #**nombre de equipo**. El contenido del mensaje deberá contar con: |PPQA, CM|
|*| Nombre del documento.|PPQA, CM|
|*| Breve descripción. |PPQA, CM|
|*| Tipo de documento/página.|PPQA, CM|
|*| Tipo de cambio.|PPQA, CM|
|2|**Ejemplo**: " https://docs.google.com/document/d/1Xc3CNqXGMp04hPRmWGksu9Fw1Af_HOaSJi6n3WSp2O8/edit?usp=sharing **Nombre:** Plantilla de Solicitud de Cambios a Línea Base** /**Descripción:** Esta plantilla nos servirá para tener un mejor formato de documentos/**Tipo de documento:** Plantilla/**Cambio:** Dinámico a Controlado."|PPQA, CM|
|3|Los encargados de verificar y controlar un **documento** son los miembros del [CCB](https://github.com/97joaquinhr/Percept/wiki/Configuration-Control-Board-(CCB)) que pertenezcan al equipo o departamento dependiendo a quien le concierne el **documento**. Los miembros del [CCB](https://github.com/97joaquinhr/Percept/wiki/Configuration-Control-Board-(CCB)) deben leer y verificar contra la [checklist de documentos de Drive](https://github.com/97joaquinhr/Percept/wiki/Checklist-de-verificaci%C3%B3n-documentos-Drive). |PPQA, CM|
|4|Para que un **documento** pase de ser **dinámico a controlado** deberá ser verificado por al menos 1 miembro del [CCB](https://github.com/97joaquinhr/Percept/wiki/Configuration-Control-Board-(CCB)).|PPQA, CM|
|5|Un **documento** pasa de ser **controlado a línea base** cuando los 5 miembros del [CCB](https://github.com/97joaquinhr/Percept/wiki/Configuration-Control-Board-(CCB)) lo hayan revisado y verificado. Si el **documento** concierne a un equipo deberá ser verificado por los 2 miembros del equipo que son miembros del [CCB](https://github.com/97joaquinhr/Percept/wiki/Configuration-Control-Board-(CCB)). |PPQA, CM|
|6|Si el **documento de Drive** pasa de ser **dinámico a controlado** se deberá cambiar en el header la categoría del documento a Controlado. Si no tiene header se agregará. (Favor de ver [plantilla de documentos word](https://docs.google.com/document/d/1WEnyh4w2Sk30p5ltbFlyQjD48L98ro3Xg7-aQGZXeo8/edit#heading=h.9p5by5ke6ps3)) Una vez que un documento pase de dinámico a controlado se deberá de empezar a seguir el siguiente proceso: [Proceso de control de cambios Drive](https://github.com/97joaquinhr/Percept/wiki/Proceso-de-control-de-cambios-Drive) el apartado de Documentos Controlados.|PPQA, CM|
|6.1|Se deberá cambiar el formato del nombre del documento a: <br/>**ID** _ **VERSIÓN** _ **NOMBRE DEL DOCUMENTO**|PPQA, CM|
|Ejemplo|D10_V1.0.0_Propuesta de mejora de procesos (PIP)|CM|
|6.2| Se agregará el documento a la [tabla de control de cambios general](https://docs.google.com/spreadsheets/d/1pDO0yV2iiOeVVhRF3ZLzok8Xw1sP0Dew_Kr8Ew0Oqj4/edit#gid=0) con los siguientes puntos:|PPQA, CM|
|*| **ID Documento:** Identificador único del documento. (No se debe cambiar)|CM|
|*| **Nombre del documento:** Nombre asignado al documento.|CM|
|*| **Fecha de creación:** Fecha de creación del documento. (No se debe cambiar)|CM|
|*| **Versión:** Versión funcional del documento.|CM|
|*| **Link a versión:** URL a la versión funcional del documento.|CM|
|*| **Responsable:** Nombre del responsable del documento que es al que se le tiene que solicitar el cambio de algún documento que sea línea base. (No se debe cambiar)|CM|
|*| **Estado:** Controlado.|CM|
|7|Si un **documento de Drive** pasa de ser **controlado a línea base** se deberá cambiar en el header la categoría del documento a Línea Base. Una vez que un documento pase de controlado a línea base se deberá de empezar a seguir el siguiente proceso: [Proceso de control de cambios Drive](https://github.com/97joaquinhr/Percept/wiki/Proceso-de-control-de-cambios-Drive) el apartado de Documentos Línea Base.|PPQA, CM|
|7.1|Se agregará el enlace al Wiki si así se requiere.|PPQA, CM|
|7.2| Se cambiará el estado del documento en la [tabla de control de cambios general](https://docs.google.com/spreadsheets/d/1pDO0yV2iiOeVVhRF3ZLzok8Xw1sP0Dew_Kr8Ew0Oqj4/edit#gid=0).
|8|Después de hacer los cambios pertinentes se debe de seguir el [Proceso de capacitación de contenido en línea base](https://github.com/97joaquinhr/Percept/wiki/Proceso-de-capacitaci%C3%B3n-de-contenido-en-l%C3%ADnea-base).|PPQA,CM| 

**Nota:**<br/>
Una vez que un elemento de configuración pasa a ser controlado, tiene que repetir el proceso para pasar a ser línea base.

## Salida
* Se logra un acuerdo con respecto al elemento de configuración, si es aprobado, se cambia la categoría del elemento de configuración, **si es un proceso** se identifican las áreas de proceso por pasos y **si es una página del Wiki** se crea un enlace al elemento de configuración en la línea base.
***
## Auditoría
* Jorge Niño - Configuration Manager
***
## Dueño del proceso
* **[Configuration Control Board (CCB)](https://github.com/97joaquinhr/Percept/wiki/Configuration-Control-Board-(CCB))**