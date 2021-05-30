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
En esta implementación del sequential file se trabaja solo con un archivo. Ósea, no usamos un archivo auxiliar. Las operaciones implementadas en el static hash son las siguientes:
* **Inserción:** Para insertar un registro .
* **Eliminación:** Para eliminar un registro .
* **Búsqueda:** Para buscar un registro se usa un binary search, aprovechando que el archivo esta ordenado físicamente. 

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