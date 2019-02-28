## Objetivos
El departamento se encuentre al tanto del formato de datos establecido, facilitando el diseño y consulta de base de datos
***

##Contenimdo
### Idioma
**Inglés** será el idioma usado en la base de datos.
***

### Nombres de Tablas, Vistas y Columnas:
**camelCase -** Los nombres empiezan con letras minúsculas y la primera letra de cada palabra nueva se empieza con mayúscula.

**Separación por Mayúsculas -**  Cada nueva palabra estará unida a la anterior, con una letra mayúscula.

**Singular -** Los nombres necesitan estar escritos en singular.

**Prefijos de 3 letras -** Los prefijos únicamente se usarán en caso de tener el nombre de una tabla repetido o ambiguo. Se  realizarán con las 3 primeras letras del Módulo u Epic al que pertenecen. En caso de que ese nombre ya exista se usarán las últimas 3 letras del Módulo o Epic.  
***

### Primary Key
**id -** La llave primaria estará en una columna llamada “id”.
***

### Foreign Key
**<tabla>Id -** En caso de incluir llaves foráneas se utilizara el nombre de la tabla y al final se le agrega el sufijo “Id”, la primera letra siendo mayúscula para mantener el formato.
***

### Índices
**< tabla >_ ix _ < columna1 > < Columna2 > -** Los índices son la primera excepción a la regla de nombramiento tipo camelCase, se pondrá el nombre de la tabla seguido de una conjunción “_ix_” y finalmente se agregan las columnas de índice en formato camelCase.
***

### Constraints
**< tabla > _ < columna > _ < constraint > -** Los Constraints son la segunda excepción en la regla de camelCase, primero la tabla a la que pertenece, guión bajo y el nombre de la columna que vigila, guión bajo y finalmente el constraint en sí, si es foreign key, lower case, etc.

EX: “new Constraint ‘user_name_lowerCase’ ”.

### Nota
Se puede utilizar otro formato para en caso de que el proyecto lo requiera.

***
## Dueño de la página
Huitznahui Bolaños

***
## Estado
Controlado