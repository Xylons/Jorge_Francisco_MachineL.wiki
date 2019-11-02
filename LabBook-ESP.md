# Primera reunión 10/10/2019
* 1- Compresión del enunciado de la práctica.
* 2- Instalación de la aplicación "Sensores multiherramienta".
* 3- Selección del sensores sobre los que se trabajará.

## Compresión del enunciado de la práctica.

> Se ha estudiado el enunciado y preguntado al profesor los puntos que no se entendían de esta.

 ## Instalación de la aplicación "Sensores multiherramienta".

> Se ha instalado la aplicación "Sensores multiherramienta" que muestra la información de los sensores del teléfono en tiempo real y representa los datos en una gráfica.

 [--> Sensores multiherramienta en movimiento imagen 1](https://drive.google.com/file/d/1kBBnKHsH3vNknpqo7u4WVsShyAxn3jnz/view?usp=sharing)

 [--> Sensores multiherramienta en movimiento imagen 2](https://drive.google.com/file/d/113n_ZyIWCqclprGYxpQZrwUyZlujVodK/view?usp=sharing)

 [--> Sensores multiherramienta en reposo imagen 1](https://drive.google.com/file/d/1Fk-ynNVR686a_gv9PkTKJ8mA4tbBpt-y/view?usp=sharing)

 [--> Sensores multiherramienta en reposo imagen2](https://drive.google.com/file/d/1mfXvAx301YaD1doBFFZ6fF7RyubWCeId/view?usp=sharing)

 [--> Sensores multiherramienta en Coche imagen1](https://drive.google.com/file/d/1KpHv4pc7lMNvyDNeA0cn2U-xSDCQxYjS/view?usp=sharing)

 [--> Sensores multiherramienta en Coche imagen2](https://drive.google.com/file/d/1D1gDyLcCX1B19UVj-WR-HRfcl8XYryC5/view?usp=sharing)

>> Se han probado distintos sensores y observado los resultados de estos en la representación gráfica, comprendiendo y discutiendo los resultados obtenidos.

 ## Selección del sensor sobre el que se trabajará 

 > Se ha decido trabajar con dos tipos de sensores **Giroscopio** y **Barómetreo**.

### Selección del sensor Giroscopio.

>> Se quiere usar ese sensor para intentar descubrir patrones de uso del teléfono móvil.

### Selección del sensor Barómetro.

>> Se quiere usar ese sensor para descubrir pautas de movimiento del usuario del teléfono móvil.

 ## Comienzo de los parámetros de filtrado

>> A parte de la discusión sobre las posibles columnas a utilizar en el trabajo, también se han definido el uso de dos días(miércoles) de datos, para evitar que la muestra sea demasiado grande. Ademas se ha empezado a hablar sobre la frecuencia de muestreo, siendo el ratio de una muestra por minuto la primera propuesta.

----

## Incidencias.

> En un primer momento se quiso trabajar únicamente con los datos del sensor **Barómetro**, pero tras hablar con el profesor creemos que es posible que los datos de la tabla sean un único nodo.

# Trabajo en remoto 13/10/2019

> Se ha comenzado a testear el filtrado de los dos primeros miércoles del dataset (04/05/16 y 11/05/16), y se han hecho pruebas para visualizar los resultados de distintos parámetros. En estas pruebas todavía no se ha realizado un filtrado del numero de muestras por tiempo y se conservan los datos originales.

[--> Sensores de orientación 3PCA-K-Means](https://drive.google.com/open?id=1yVdZQbraD6_8SP0Q-r9hMHQTspLhJk5_)

[--> Sensores de presión 3PCA-K-Means](https://drive.google.com/open?id=1mw6LR2jV6Cbv1MY4-M2ISJgeW0F781ad)

[--> Sensores de giroscopio MEANS 3PCA-K-Means](https://drive.google.com/open?id=1apUPmETOaO7YnQ5xKQaosPf8ZU5A1jjV)

[--> Sensores de aceleración lineal MEANS 3PCA-K-Means](https://drive.google.com/open?id=13UyoSlqHXQUNFhz4PmXIwELZCVddaDdc)

[--> Sensores de aceleración MEANS 3PCA-K-Means](https://drive.google.com/open?id=1ZNeBlsxPFStDETmwoeLFjh5ba3DCzVuw)

# Reunión 14/10/2019

>Se han observado las imágenes del 13/10/2019, tras una deliberación se ha decidido usar los sensores de **Orientación** y **Presión**, ya que creemos que esos sensores proporcionan una informacion más "entendible" que las no seleccionadas, esta decisión no imposibilita que en un futuro se cambien los sensores seleccionados o se seleccionen sensores desechados.

# Trabajo en remoto 16/10/2019

>Hemos empezado a realizar pruebas para determinar el numero de clusters que vamos a determinar, para ello, hemos realizado una análisis de distorsión y silhouette, así como la ejecución del algoritmo jerárquico. En los resultados podemos ver cómo una 'k' de 7 o 10, tienen el mejor balance.

[--> Sensor de orientación MEAN Distorsión](https://drive.google.com/open?id=1PSrTMEDPzDLC7midcXiVlogJFd7O_xKr)

[--> Sensor de orientación MEAN Silhouette](https://drive.google.com/open?id=13CvcA4_mCQpsUjZRIfU2lutzrc5kKSSM)

[--> Sensor de orientación MEAN Algoritmo Jerárquico](https://drive.google.com/open?id=17aNF4q9u9_uJOvd2s6tpS-gM3cTVUnZn)

[--> Sensor de orientación MEAN Gráfica 2D Jerárquico](https://drive.google.com/open?id=1HgMevpZ8_6_6HEKFpOVzRVA-ZVtjoFQJ)

# Trabajo en remoto 28/10/2019

>Unificar la visión sobre la gráfica e identificar posibles nodos.

[--> Nodos identificados](https://drive.google.com/file/d/1JzQt-GOVg0lxTsM2uKEYauOM7MxIiZXA/view?usp=sharing)

# 31/10/2019

> Por decisión consensuada, se ha decidido eliminar del data set los datos correspondientes al ***Azimuth*** ya que estos datos proporcionaban a las gráficas una gran cantidad de ruido.
Analizando los valores de Distorsión y Silhouette, para ayudarnos a decidir el tamaño de k, decidimos elegir el valor 6 ya que parece el más optimo.

[--> Imagen de Gráfica de Distorsión y Silhouette](https://drive.google.com/open?id=1jQumOPtkowEov7oNd__u-Qgm-yGMK3cY)

[--> Detalle ampliado de las gráficas](https://drive.google.com/open?id=1jaD50EGeyVzXcY2lXFepkyOm2jpaa7nm)

>Asignando el tamaño 6 a el valor de k para el algoritmo k-means obtenemos la siguiente gráfica.

[--> Gráfica de grupos con k=6](https://drive.google.com/open?id=1Eq_dRwGoUo4RcNJskaa0W0uienlmPrHb)

>Según nuestra hipótesis inicial la posición (0,0) indica que el móvil esta reposando en alguna superficie de manera horizontal, pero el grupo central (en color verde pistacho) nos está agrupando demasiados valores de ***roll*** por lo que no se ajusta con la realidad, esto mismo ocurre con los otros grupos, están agrupando valores muy alejados y que podrían tener distintas interpretaciones.

>Por lo que se ve k=6 no es suficiente para agrupar con precisión. 

>Observando de nuevo la gráfica de Distorsión y Silhouette, se ha visto que hay un valor que nos podría servir en k=11

[--> Ampliación 2 de la Gráfica de Distosión y Silhouette](https://drive.google.com/open?id=1sK7ihniQjrqMBlh-gnZv-YGEB3-zvPPy)

> Al asignar k=11 tenemos como salida la siguiente gráfica.

[--> Gráfica k-means con k=11](https://drive.google.com/open?id=1UOPGOo9ejMUzD3ewMs_2E-bGuoSzs-WM)

> Aquí podemos ver que ha mejorado la agrupación con respecto a la anterior, pese a que ha encontrado demasiados centroides en la parte central que formarían parte del mismo grupo, el único grupo que sigue siendo demasiado grande es el que aparece de color oscuro en la imagen. 

[--> Grafica K-Means con los datos sin normalizar.](https://drive.google.com/open?id=1B25SWB9PIcnS3ZeeFjoSgWIGvSKOb6an)
 
> Esta grafica nos ayuda a identificar los centroides a simple vista con su Label. De esta manera podemos saber que cluster podemos separar para un análisis por separado. Resultados de este clustering: 
               
    [90.46121485  7.16307386]                label: 0 number of ocurrences: 134
    [-15.48845981  -6.61522863]              label: 1 number of ocurrences: 131
    [-1.76041326e+02 -1.31906732e-01]        label: 2 number of ocurrences: 303
    [178.47963658   2.86184394]              label: 3 number of ocurrences: 251
    [ 3.29850709 -2.59020828]                label: 4 number of ocurrences: 398
    [169.07920898 -80.04605204]              label: 5 number of ocurrences: 33
    [-0.52997405 -1.33862357]                label: 6 number of ocurrences: 698
    [-171.85684059   45.31920777]            label: 7 number of ocurrences: 31
    [-69.84247124  -1.07107621]              label: 8 number of ocurrences: 47
    [  7.88620724 -45.94611474]              label: 9 number of ocurrences: 38
    [-21.2685327   60.98562532]              label: 10 number of ocurrences: 11

# Interpretación de datos 2/11/2019

> Hemos unificado los nodos 1, 4 y 6 ya que creemos que pertenecen al mismo grupo.

[--> Nodo 0](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%200.png)

> El usuario puede estar haciendo una foto, una vídeo llamada ...

[--> Nodos 1, 4 y 6](
https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%201.png)

> El usuario puede tener el dispositivo en reposo.

[--> Nodo 2](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%202.png)

> El usuario tiene el dispositivo boca abajo, puede que en modo no molestar.

[--> Nodo 3](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%203.png)

> El usuario tiene el dispositivo boca arriba.

[--> Nodo 5](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%205.png)

> El usuario puede estar mirando el dispositivo de una forma normal en vertical.

[--> Nodo 7](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%207.png)

> El usuario puede estar mirando su dispositivo en vertical, en la cama o recostado en una silla.

[--> Nodo 8](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%208.png)

> El usuario puede estar mirando su dispositivo en horizontal, en la cama o recostado en una silla.

[--> Nodo 9](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%209.png)

> El usuario puede estar mirando su vertical por debajo de la cabeza.

[--> Nodo 10](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%2010.png)

> El usuario puede estar mirando su dispositivo en vertical, en la cama o recostado en una silla.
