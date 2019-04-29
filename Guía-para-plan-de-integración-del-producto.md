## Objetivo
Establecer una guía que permita a los equipos de desarrollo preparar un plan para la integración de sus productos. Esta guía sirve para ejemplificar y clarificar el plan de integración de producto.
***

## Contenido
La correcta integración del producto es fundamental para poder desarrollar productos funcionales que cumplan con las características establecidas. Para garantizar una correcta integración del producto es necesario tener un plan de cómo se hará. Este plan es adaptable a cada equipo de desarrollo y a continuación se listan los pasos tentativos a seguir para un plan de integración del producto completo.

1. Identificar los componentes a integrar. 
<br>Ej. 
    * Los módulos del framework
    * Las ramas de código
    * Los manuales 
    * Documentación general que se entregará al cliente

2. Identificar qué tipo de verificaciones se necesitarán para poderse integrar y establecer valores y parámetros para ellas. 
<br>Ej. 
    * 90% de pruebas aprobadas
    * 5 integrantes necesitan verificar el código)
3. Identificar posibles estrategias de integración 
<br>Ej. 
    * Automatización por medio de [webhooks](https://webhooks.pbworks.com/w/page/13385124/FrontPage)
    * Scripts 
    * De forma manual
4. Seleccionar la estrategia que más convenga de acuerdo al proyecto y al equipo de desarrollo.

5. De acuerdo a la estrategia, definir el ambiente de integración, si se escogió automatización con Webhooks en este paso se define el webhook. Si fue un script, se determina en dónde se guardará, en qué lenguaje, etc. Para una integración manual se establece al último responsable y criterios o procesos que deben suceder para integrar 
<br> Ej. 
    * Solicitud formal por parte del equipo de desarrollo
    * Fecha de transición definida, etc.)
6. Desarrollar el ambiente de integración. 
<br>Ej. 
    * Contratar el webhook o desarrollar el script. En caso de que el desarrollo del ambiente de integración se considere imposible hacer en este momento por falta de conocimiento de tecnología o cualquier otro caso, establecer un plan para cómo lograr el desarrollo completo del ambiente.)
7. Establecer una fecha en la que se revisará la estrategia para determinar si sigue siendo la que más conviene.
8. Establecer una fecha en la que se revisará el ambiente de integración para determinar si sigue siendo el adecuado.
9. Documentar lo anterior, puede ser en la wiki de cada equipo de desarrollo o en un documento de Google Drive.

***
### Responsable:
* Francisco Palacios

### Estado
Controlado