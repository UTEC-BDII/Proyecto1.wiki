# Proyecto1
## Integrantes:
* Jorge Castillo
* Luis Carbajal
* José Sánchez

## Introducción
El objetivo del proyecto es organizar dos data sets usando las técnicas de static hash y sequential file. Vamos a usar dos data sets para cada técnica de organización. Los data sets fueron sacados de esta [pagina](https://www.kaggle.com/datasets). Los resultados que se espera obtener son los siguientes.

## Fundamentos y descripción de las técnicas usadas
Las técnicas de organización que implementaremos son el static hash y el sequential file. 
### Static hash
El static hash guarda los registros en buckets, estos buckets estarán en un índice que es un archivo. El índice almacena como máximo 100 buckets y los buckets almacenan como máximo 10 registros. Las operaciones implementadas en el static hash son las siguientes:
* **Inserción:** Para insertar un registro primero se pasa la llave de este por nuestra función hash, la cual le saca el modulo de 100 a la llave. El valor que retorne la función se usara como dirección lógica del bucket en el que se ubicara nuestro registro. Si el bucket esta lleno, ósea tiene mas de 10 registros, se crea un nuevo bucket y se escribe donde estaba el bucket lleno. En este bucket se pone nuestro registro. El bucket lleno se moverá hacia el final del index file. 
* **Eliminación:** Para eliminar un registro .
* **Búsqueda:** Para buscar un registro se necesita su llave. Pues, con su llave se halla el bucket donde esta ubicado. Ya en el bucket, lo recorremos todo buscando nuestro registro. Si no lo encontramos y hay buckets desbordados, vamos a esos buckets y seguimos buscando.

### Sequential file
Nuestr implementación del sequential file maneja dos archivos, uno principal de data y otro binario donde se ejecutan las operaciones. No usamos un archivo auxiliar para manejar nuevos registros, pues los insertamos al final del archivo donde van los registros validos. Para hacer esto y seguir cumpliendo las propiedades del sequential file, se guarda el numero de registros validos y auxiliares para ejecutar las operaciones del sequential como el binary search solo con los registros validos. Además, los registros validos están ordenados físicamente mientras los auxiliares no necesariamente.
Asimismo, nuestro sequential file maneja solo archivos de longitud fija debido a que usa binary search para la mayoría de sus métodos. Adicionalmente, puede trabajar con cualquier clase de record debido al uso de templates T, siendo el tipo de dato de la llave, y Record, siendo la clase del registro. Los registros deberían tener al menos 2 atributos llamados llave (identificador del registro) y next (posición del siguiente registro), siendo este ultimo de tipo long. Para el sequential file sí se implemento la búsqueda por rango, además de la búsqueda puntual. Para ambas se usara el binary search. Las operaciones implementadas en el Sequential hash son las siguientes:
* **Inserción:** Para insertar un registro .
* **Eliminación:** Para eliminar un registro .
* **Búsqueda puntual:** Para buscar un registro por su llave (key), leemos el archivo binario y aplicamos binary search para hallar la posición del registro. Si el registro no es encontrado, lo leemos y mientras el siguiente registro este entre los auxiliares, se sigue buscando la llave. Por otro lado, si sí hallamos la posición del registro, leemos esa posición y retornamos el registro.
* **Búsqueda por rango:** Se usa un binary search, aprovechando que el archivo esta ordenado físicamente. Primero, verificaremos que el ultimo valor del rango sea mayor al valor inicial de este. Si no es así, retornaremos error, si sí es así continuamos. Leemos el archivo binario y hacemos binary search para encontrar la posición del primer valor del rango. Si la posición no es encontrada se verifica si es menor a cero o mayor. Si es menor, vamos a la posición del primer registro, de lo contrario, vamos a la posición del registro siguiente. Si la posición sí fue encontrada simplemente vamos hacia esa posición. Después, se lee la posición en la que se este en el archivo y mientras no se este al final del file y la llave del registro que se lee sea menor o igual que el valor final del rango se inserta este registro a un vector. Cuando se termine de leer todos los registros encontrados que estén dentro del rango, se retorna el vector con todos estos registros.

## Resultados Experimentales
- Cuadro y/o gráfico comparativo de
desempeño de las técnicas de indexación
de archivos sobre el dominio de datos.
Tanto para inserción como para
búsqueda.
- Considerar dos métricas: total de accesos
a disco duro (read & write) y tiempo de
ejecución en milisegundos.
- Discusión y análisis de los resultados
experimentales.

## Pruebas de uso
- Presentar las pruebas de uso de la
aplicación.
- Muestre la funcionalidad del aplicativo
mediante un video (deben participar todos
los miembros del grupo).