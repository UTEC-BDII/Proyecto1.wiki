## Fundamentos y descripción de las técnicas usadas

Las técnicas de organización que implementaremos son el static hash y el sequential file. 
### Static hash
El static hash guarda los registros en buckets, estos buckets estarán en un índice que es un archivo. El índice almacena como máximo 100 buckets y los buckets almacenan como máximo 10 registros. Las operaciones implementadas en el static hash son las siguientes:
* **Inserción:** Para insertar un registro primero se pasa la llave de este por nuestra función hash, la cual le saca el modulo de 100 a la llave. El valor que retorne la función se usara como dirección lógica del bucket en el que se ubicara nuestro registro. Si el bucket esta lleno, ósea tiene mas de 10 registros, se crea un nuevo bucket y se escribe donde estaba el bucket lleno. En este bucket se pone nuestro registro. El bucket lleno se moverá hacia el final del index file. 
* **Eliminación:** Para eliminar un registro .
* **Búsqueda:** Para buscar un registro se necesita su llave. Pues, con su llave se halla el bucket donde esta ubicado. Ya en el bucket, lo recorremos todo buscando nuestro registro. Si no lo encontramos y hay buckets desbordados, vamos a esos buckets y seguimos buscando.