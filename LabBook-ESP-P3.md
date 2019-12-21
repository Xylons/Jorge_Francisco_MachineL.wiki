# Primera reunión 14/11/2019
* 1- Comprensión del enunciado de la práctica.
* 2- Instalación de las herramientas necesarias para la realización de la práctica.
* 3- Descargar el material necesario para la realización de la práctica.
> Se ha implementado en Visual Studio los métodos de KNN definidos en el Google Colab 
[KNN - Classification - Iris DataSet.ipynb](https://colab.research.google.com/drive/1_fkYEDwrW_crdum8LRUs0p3uxFmeMko#scrollTo=Qw1rvr-v5dy5)
> Se ha probado el correcto funcionamiento de los métodos implementados.
## Conclusión.
> Basándose en la matriz de confusión el algoritmo siempre detecta que no está sucediendo un ataque, ya que el número de ataques es muy inferior al número de no ataques.
> Tras comentarlo en clase, el profesor nos ofreció varias opciones (Estas opciones se valorarán después de primera iteración en la fase de ***Improvement***).
>> Tomar las muestras inmediatas superiores e inferiores de los ataques.<br>
>> Realizar clustering.<br>
>> Reducir el número de no ataques.
# Trabajo en clase 21/11/2019
> Se ha comprendido la representación de la gráfica de parametrización.
## Errores
> En la gráfica de parametrización a cada integrante del grupo nos salían diversos resultados.
> Solucionamos ese problema poniendo como parámetro ***random_state=999*** en la función ***train_test_split***, así nos sale a todos los compañeros la misma gráfica.
# Trabajo en remoto 08/12/2019
> Se ha comenzado con la parte práctica de DT Spark, se han estudiado los ejemplos realizados en clase y se han seleccionado cuales se creen que pueden ser aplicados a la práctica.<br>
> Se ha ejecutado el ramdom forest y se ha llegado a la conclusión de que carece de utilidad.
# Trabajo en clase 12/12/2019
> Se ha realizado en ***Spark*** el árbol de decisión y la matriz de confusión.
> Para la mejora del .csv se ha incrementado el número de ataques cogiendo en el .csv de la primera práctica los 10 valores inmediatos superiores e inferiores de un ataque, y para reducir los no ataques usamos dos formas.<br>
>> 1- Reducir el número de muestras reduciendo el intervalo. <br>
>> 2- Realizar clustering y coger los centroides como valores.
## Errores
> En un primer momento no se podía mostrar la matriz de confusión en el ***Spark***, para solucionar ese problema es necesario realizar un casteo a la tabla ***Ataques*** a double.<br>
Una vez conseguida la matriz de confusión vimos que debido a que hay pocos ataques, al realizar la división entre train/test no había ningun ataque en test.<br>
# Trabajo en remoto 16/12/2019
> Se ha solucionado el problema de la división entre train/test con 0 ataques en test, diviendo el csv original en 2, uno para todos los ataques y otro sin ataques. Una vez tenemos los csv separados hacemos la división de 0'8 para train y 0'2 para test en cada dataset respectivamente y luego las unimos. De esta forma nos aseguramos de tener la misma cantidad de ataques respectivamente que en el original. <br>
> Se han realizado las operaciones de ***KNN*** y ***Spark*** al .csv ya mejorado, se han discutido los resultados obtenidos en comparación al .csv sin mejorar.
# Mejora de Spark 20/12/2019
> Se ha probado los valores del decision tree a modificar el parámetro maxDepth entre valores de 2 a 30. Adjuntamos capturas:
Comparando los valores que nos ha dado al analizar el dataset D8, el que mejor resultado nos ha dado es maxDepth 10, al usar valores inferiores inferiores o superiores se emperoaba el resultado.
En el dataset C1K se han hecho las mismas pruebas, y la que mejor resultado nos ofrece es maxDepth 15, si se introducía un maxDepth interior se empeoraban los resultados, con resultados superiores a 15 se mantenían los mismos resultados.
Al modificar el valor de minInstancesPerNode empeoraba los resultados en los dos dataset, tanto si se ampliaba como si se reducía, por lo que se ha mantenido el valor 20.
Por último se ha probado a modifica el valor de impurity cambiando de “Gini” a “entropy”,pero con “Gini” todos los resultados han sido mejores.

En resumen el mejor resultado que se ha conseguido en Spark ha sido para D8:
profundidad= 15, minInstancesPerNode= 20 e impurity =Gini
![](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/ScreencapsP2/Spark/D8SparkComparison.png)
Para C1K: <br>
profundidad= 15 hasta 30, minInstancesPerNode= 20 e impurity =Gini
![](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/ScreencapsP2/Spark/C1KSparkComparison.png)
Para el dataset original no se ha visto ninguna mejora.

# Anexo BIGML
Debido a que se ha visto la herramienta en el curso de redes neuronales, y que no sabíamos que variables elegir, se ha subido el dataset a la web de BigMl. En un principio se ejecutó con todos los algoritmos para ver los resultados.<br>
![](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/ScreencapsP2/Spark/bigml1.png?raw=true)<br>
En principio se usó el modo de ensembles para obtener el peso de variables.<br>
![](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/ScreencapsP2/Spark/bigml2.png)<br>
El profesor nos indicó que OptiML daba buenos resultados, investigando un poco, hemos ejecutado OptiML y seleccionando un random forest que tenía el mejor resultado nos daba un peso de variables similar.<br>
![](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/ScreencapsP2/Spark/bligml3.png)<br>
