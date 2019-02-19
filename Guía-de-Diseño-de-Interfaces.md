## Descripción
Esta guía marca la línea de diseño del departamento. 

## Objetivo
Estandarizar el diseño de las aplicaciones desarrolladas por el departamento siguiendo buenas prácticas de UX y UI.

## Índice
* [1. Elegir paleta de colores](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#1-elegir-paleta-de-colores)
* [2. Fondo de color, letras del mismo color en otro tono](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#2-fondo-de-color-letras-del-mismo-color-en-otro-tono)
* [3. Para dar jerarquía al texto, prioriza colores y font weight en lugar de font size](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#3-para-dar-jerarqu%C3%ADa-al-texto-prioriza-colores-y-font-weight-en-lugar-de-font-size)
* [4. No todos los botones llevan fondo](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#4-no-todos-los-botones-llevan-fondo)
* [5. Las sombras deben tener un offset vertical](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#5-las-sombras-deben-tener-un-offset-vertical)
* [6. No uses tantos bordes](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#6-no-uses-tantos-bordes)
* [7. No agrandes iconos que están diseñados para usarse en tamaños chicos](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#7-no-agrandes-iconos-que-están-diseñados-para-usarse-en-tamaños-chicos)
* [8. Usa iconos en las listas, en lugar de bullet estándar](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#8-usa-iconos-en-las-listas-en-lugar-de-bullets-estándar) 
* [9. Tablas](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#9-tablas)
  * No uses tantos bordes
  * No todo necesita una columna, por ejemplo: el rol puede estar abajo del nombre
  * Usa color para dar jerarquía, por ejemplo: el rol está en un tono más claro que el nombre de la persona
  * Usa color para comunicar mejor la información de la tabla, por ejemplo: estatus con colores
* [10. Piensa fuera de la base datos](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#10-piensa-fuera-de-la-base-datos)
  * Da jerarquía con colores, por ejemplo: el nombre está mas obscuro que el teléfono y el precio que la dirección
  * Si el label es evidente, probablemente no sea necesario. Por ejemplo: es evidente que es número de teléfono
    * Es evidente que es una dirección
    * Es evidente que es el precio
  * Presenta la información de una manera más entendible. En lugar de "Constucción: 2014", "Construida hace 5 años"
    * En lugar de "Bedrooms: 3", "3 bedrooms"
* [11. Usa fondos claros, con letras más obscuras. En lugar de fondos obscuros, con letras en tono claro](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#11-usa-fondos-claros-con-letras-más-obscuras-en-lugar-de-fondos-obscuros-con-letras-en-tono-claro)
* [12. Escribe los textos en lenguaje más natural](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#12-escribe-los-textos-en-lenguaje-más-natural)
* [13. Los labels son secundarios, lo que importa es el valor](https://github.com/97joaquinhr/Percept/wiki/Gu%C3%ADa-de-Diseño-de-Interfaces#13-los-labels-son-secundarios-lo-que-importa-es-el-valor)

## Contenido
### 1. Elegir paleta de colores
[Descargar paleta de colores](https://drive.google.com/file/d/1-ZF2EgIFNOSX9DWreHPNfgAfBswpyea1/view?usp=sharing)

* Un color para éxito, error, advertencia, neutros y primario
* Al menos 7 tonalidades por color
* El tono más claro debe pensarse como un fondo, el más obscuro como el texto en ese fondo
* Se recomienda usar los siguientes tonos, pero si es necesario para el proyecto, pueden cambiarse los colores

![Paleta de colores](https://drive.google.com/uc?export=view&id=1RPdG0T5klIgNH8LdbRKKXAR3Iexen6Mc)
![Advertencia](https://drive.google.com/uc?export=view&id=1hrvJprSRcITwXXyVHM5851TI1XJCYinv)

***




### 2. Fondo de color, letras del mismo color en otro tono
* La interfaz se ve más limpia
* Las letras y el fondo no "chocan" 


![Colores](https://drive.google.com/uc?export=view&id=1VbmbGNmPuFhlxLqWMz_VW9_Y-pYlRFvY)
![Colores2](https://drive.google.com/uc?export=view&id=1o3CbQ7_HffjcebxcnWhLdCkp1uKde2or)


***




### 3. Para dar jerarquía al texto, prioriza colores y font weight en lugar de font size
Normalmente pensamos:

* ¿Es importante? Aumenta el tamaño de letra. Mejor usa un tono más obscuro o más font weight.

* ¿No es tan importante? Hazlo más chico. Mejor usa un tono más claro o menos font weight.

* Ejemplo:
    * Títulos: gris obscuro
    * Contenido: gris neutro
    * Contenido auxiliar: gris claro

![Textos](https://drive.google.com/uc?export=view&id=128FR7VGtrBxHl5wAfnCS86WJK7P6iMQ1)
![Textos2](https://drive.google.com/uc?export=view&id=1GGm42dtKR_2hb6ylQB5R5SidYtmS02zV)

***




### 4. No todos los botones llevan fondo
* Al utilizar botones, existe una jerarquía de botones y no es necesario agregar un fondo a cada botón
* La interfaz se ve más limpia
* Priorizas los botones del más al menos importante usando diseño y color

![Botones5](https://drive.google.com/uc?export=view&id=1UcBE85rR-cPXamZTOuw9aaiT5AgOC061)
![Botones2](https://drive.google.com/uc?export=view&id=1reckPgt8O7uZZLkS745UPkJb2Y-lZ7XY)
![Botones6](https://drive.google.com/uc?export=view&id=1PT9R_oWB2Rn_WVS4tch33kpRpfZlXLwb)

***




### 5. Las sombras deben tener un offset vertical
* Simulas una fuente de luz desde arriba y se ve más natural

![Sombras2](https://drive.google.com/uc?export=view&id=17YZ2pouTWOIPcYhVZHaDmu3ujWJU_Nqw)
![Sombras](https://drive.google.com/uc?export=view&id=14IUoiTajFSlFU4hCFVjf2_x8zzViQ8AA)

***




### 6. No uses tantos bordes
* Los bordes hacen sentir al diseño sobrecargado y encimado.

* **Usa sombras**
![MenosBordes2](https://drive.google.com/uc?export=view&id=178IiBXCBBtfg1d3766L3KazpzJkaVs8k)

* **Usa otro color de fondo**
![MenosBordes4](https://drive.google.com/uc?export=view&id=1thpn3x_MzLXE6ugc4xecdluy3qweP4Rg)

* **Usa espacios**
![MenosBordes3](https://drive.google.com/uc?export=view&id=1RzvdqrKzZELvVPz14bBPU5bNoqMaedJs)

* **Combínalos**
![MenosBordes](https://drive.google.com/uc?export=view&id=13bTMsPjLuVE-K-dGZrpuiYS7O0MIaTXK)

***




### 7. No agrandes iconos que están diseñados para usarse en tamaños chicos
* Los iconos normalmente están pensados para usarse a 24px o menos.
* Como alternativa, puedes usar un círculo con color de fondo

![Iconos](https://drive.google.com/uc?export=view&id=1kXU-DNyfbN4vGAMG8k0uOZDDbYW1YAKO)
![Iconos2](https://drive.google.com/uc?export=view&id=1W_FUYGQs3gZaqFy41rOPB1XQxSyHbPT2)

***




### 8. Usa iconos en las listas, en lugar de bullets estándar
* Es una manera muy simple de hacer que se vea mejor "diseñado"
 
![Bullets](https://drive.google.com/uc?export=view&id=1f5uGRYY-ZgMb_DjWVk75Ex7YmDufrAVg)

***




### 9. Tablas

* No uses tantos bordes

* No todo necesita una columna, por ejemplo: el rol puede estar abajo del nombre

* Usa color para dar jerarquía, por ejemplo: el rol está en un tono más claro que el nombre de la persona

* Usa color para comunicar mejor la información de la tabla, por ejemplo: estatus con colores

![Tablas2](https://drive.google.com/uc?export=view&id=1tKkf-1e5dj-PfJHUX2XZCcFTHiSQE9-O)

***




### 10. Piensa fuera de la base datos

* Da jerarquía con colores, por ejemplo: el nombre está mas obscuro que el teléfono y el precio que la dirección

* Si el label es evidente, probablemente no sea necesario. Por ejemplo: es evidente que es número de teléfono
    * Es evidente que es una dirección
    * Es evidente que es el precio

* Presenta la información de una manera más entendible. En lugar de "Constucción: 2014", "Construida hace 5 años"
    * En lugar de "Bedrooms: 3", "3 bedrooms"

![BaseDatos](https://drive.google.com/uc?export=view&id=1by1EFT2JWRXMQcTXVTQoefl6HOFnODFx)

***




### 11. Usa fondos claros, con letras más obscuras. En lugar de fondos obscuros, con letras en tono claro
* Es más legible y no se "roba" la atención en el la interfaz

![Fondos](https://drive.google.com/uc?export=view&id=1S7_zVcrCQYyOUSXhBZciSdrns-xdAVPk)

***




### 12. Escribe los textos en lenguaje más natural
* En lugar de "In stock: 12", "12 left in stock"

![Labels2](https://drive.google.com/uc?export=view&id=1ImnoEmhbOrw2M0avGU3ohy478X-UjXmU)

***




### 13. Los labels son secundarios, lo que importa es el valor
* El 82 es el dato importante
* Dale importancia/jerarquía con otro color y tamaño

![Labels](https://drive.google.com/uc?export=view&id=1GORcWdUqoN8nFJouLPx6svaZ8hBXB0y-)