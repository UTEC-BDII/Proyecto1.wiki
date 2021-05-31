El objetivo del proyecto es organizar dos data sets usando las técnicas de static hash y sequential file, así como entender y aplicar los algoritmos de almacenamiento de archivos físicos en estas. Para ello, vamos a hacer uso de dos data sets para cada técnica de organización. Los data sets fueron recuperados de la página [Kaggle](https://www.kaggle.com/datasets).

## Market Basket Analysis Data
El primer dataset con el que se trabajó fue el de [Market Basket Analysis Data](https://www.kaggle.com/ahmtcnbs/datasets-for-appiori). Contiene información sobre la adquisición y venta de ciertos productos a través de su presencia en las canastas de mercado registradas en un archivo csv. Fue subido para análisis de reglas de asociación y cuenta con 999 registros, cada uno con 17 campos (columnas) que representan lo siguiente:

<ul>
<li> **ID:** Identificador de cada canasta. Es un valor entero. Este campo fue tomado como key en la construcción del registro.</li>
<li>Apple: Da información sobre las ventas de manzanas. Es un valor booleano.</li>
<li>Bread: Da información sobre las ventas de pan. Es un valor booleano.</li>
<li>Butter: Da información sobre las ventas de mantequilla. Es un valor booleano.</li>
<li>Cheese: Da información sobre las ventas de queso. Es un valor booleano.</li>
<li>Corn: Da información sobre las ventas de maíz. Es un valor booleano.</li>
<li>Dill: Da información sobre las ventas de eneldo. Es un valor booleano.</li>
<li>Eggs: Da información sobre las ventas de huevos. Es un valor booleano.</li>
<li>Ice cream: Da información sobre las ventas de helado. Es un valor booleano.</li>
<li>Kidney Beans: Da información sobre las ventas de frijoles. Es un valor booleano.</li>
<li>Milk: Da información sobre las ventas de leche. Es un valor booleano.</li>
<li>Nutmeg: Da información sobre las ventas de nuez moscada. Es un valor booleano.</li>
<li>Onion: Da información sobre las ventas de cebollas. Es un valor booleano.</li>
<li>Sugar: Da información sobre las ventas de azúcar. Es un valor booleano.</li>
<li>Unicorn: Da información sobre las ventas de unicornio. Es un valor booleano.</li>
<li>Yogurt: Da información sobre las ventas de yogur. Es un valor booleano.</li>
<li>Chocolate: Da información sobre las ventas de chocolate. Es un valor booleano.</li>
</ul>

## World Population by Year
El segundo dataset con el que se trabajó fue el de [World Population by Year](https://www.kaggle.com/sansuthi/world-population-by-year). Contiene información sobre la población mundial, y algunas otras métricas, en un año específico recuperadas de la página [Worldmeter](https://www.worldometers.info/) y registradas en un archivo csv. Trabaja con los años desde 1951 hasta 2020 y cuenta con 70 registros, cada uno con 7 campos (columnas) que representan lo siguiente:

<ul>
<li>Year: Año para el que se realiza el análisis. Es un valor entero. Este campo fue tomado como key en la construcción del registro.</li>
<li>Population: Población mundial. Es un valor entero.</li>
<li>ChangePerc: Cambio anual en porcentaje. Es un valor decimal.</li>
<li>NetChange: Cambio total anual. Es un valor entero.</li>
<li>Density: Densidad en P/Km². Es un valor entero.</li>
<li>Urban: Población urbana. Es un valor entero.</li>
<li>UrbanPerc: Población urbana en porcentaje. Es un valor entero.</li>
</ul>

## Resultados esperados
Al finalizar el análisis, se espera obtener un programa que permita al usuario acceder a estos dos datasets con cualquiera de las dos técnicas de organización de archivos y realizar sobre estos cualquiera de las operaciones básicas implementadas, las cuales son inserción, eliminación, búsqueda y búsqueda por rango.
