# Primera reunión 14/11/2019
* 1- Compresión del enunciado de la práctica.
* 2- Instalación de las herramientas necesarias para la realización de la práctica.
* 3- Descargar el material necesario para la realización de la práctica.
> Se ha implementado en Visual Studio los métodos de KNN definidos en el Google Colab 
[KNN - Classification - Iris DataSet.ipynb](https://colab.research.google.com/drive/1_fkYEDwrW_crdum8LRUs0p3uxFmeMko#scrollTo=Qw1rvr-v5dy5)
> Se ha probado el correcto funcionamiento de los métodos implementados.
## Conclusión.
> Basándose en la matriz de confusión el algoritmo siempre detecta que no está sucediendo un ataque, ya que el número de ataques es muy inferior al número de no ataques.
> Tras comentarlo en clase, el profesor no ofreció varias opciones (Estas opciones se valorarán después de primera iteración en la fase de ***Improvement***).
>> Tomar las muestras inmeditas superiores e inferiores de los ataques.<br>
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
> En un primer momento no se podía mostrar la matriz de confusión en el ***Spark***, para solucionar ese problema es necesario realizar un casteo a la tabla ***Ataques*** a double.
# Trabajo en remoto 16/12/2019
> Se han realizado las operaciones de ***KNN*** y ***Spark*** al .csv ya mejorado, se han discutido los resultados obtenidos en comparación al .csv sin mejorar.
# Anexo BIGML