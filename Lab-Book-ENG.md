# First meeting 10/10/2019
* 1- Understand the work to do.
* 2- Install the APK "Sensores multiherramienta".
* 3- Select which sensors will be used.

## Understand the work.

> We have studied the statement and We ask the teacher about questions of the statement.

 ## Install the APK "Sensores multiherramienta".

> We have install the APK "Sensores multiherramienta" which shows the information of the phone's sensors in real time and represents the data in a graph.

 [--> "Sensores multiherramienta" APK moving imagen 1](https://drive.google.com/file/d/1kBBnKHsH3vNknpqo7u4WVsShyAxn3jnz/view?usp=sharing)

 [--> "Sensores multiherramienta" APK moving imagen 2](https://drive.google.com/file/d/113n_ZyIWCqclprGYxpQZrwUyZlujVodK/view?usp=sharing)

 [--> "Sensores multiherramienta" APK resting imagen 1](https://drive.google.com/file/d/1Fk-ynNVR686a_gv9PkTKJ8mA4tbBpt-y/view?usp=sharing)

 [--> "Sensores multiherramienta" APK resting imagen2](https://drive.google.com/file/d/1mfXvAx301YaD1doBFFZ6fF7RyubWCeId/view?usp=sharing)

 [--> "Sensores multiherramienta" APK by car imagen1](https://drive.google.com/file/d/1KpHv4pc7lMNvyDNeA0cn2U-xSDCQxYjS/view?usp=sharing)

 [--> "Sensores multiherramienta" APK by car imagen2](https://drive.google.com/file/d/1D1gDyLcCX1B19UVj-WR-HRfcl8XYryC5/view?usp=sharing)

>> We have tested various sensors and observed the results of the graph.
>> We have discussed and understood the results obtained.

 ## Select which sensors will be used

 > We have decided to work with the sensors **Giroscopio** y **Barómetreo**.

### Sensor Giroscopio.

>> We want to discover behavior patterns.

### Sensor Barómetro.

>> We want to discover movement patterns.

 ## Start of the flitering params

>> We have defined the use of two Wednesdays, to prevent the sample from being too large.
>> We have begun to talk about the sampling frequency, the ratio of one sample per minute being the first proposal.

----

## Incidence.

> At first, we wanted to work only with the sensor data **Barometer**, but after talking with the teacher we believe that it is possible that the data in the table are a single node.

# Remote work 13/10/2019

> The filtering of the first two Wednesday of the dataset has begun (04/05/16 y 11/05/16), and we have displyed the results of different parameters.
> In these tests, the number of samples per time has not yet been filtered and the original data is maintained.

[--> Orientation sensor 3PCA-K-Means](https://drive.google.com/open?id=1yVdZQbraD6_8SP0Q-r9hMHQTspLhJk5_)

[--> Pressure sensor 3PCA-K-Means](https://drive.google.com/open?id=1mw6LR2jV6Cbv1MY4-M2ISJgeW0F781ad)

[--> Gyroscope sensor MEANS 3PCA-K-Means](https://drive.google.com/open?id=1apUPmETOaO7YnQ5xKQaosPf8ZU5A1jjV)

[--> Linear acceleration sensor MEANS 3PCA-K-Means](https://drive.google.com/open?id=13UyoSlqHXQUNFhz4PmXIwELZCVddaDdc)

[--> Acceleration sensor MEANS 3PCA-K-Means](https://drive.google.com/open?id=1ZNeBlsxPFStDETmwoeLFjh5ba3DCzVuw)

# Meeting 14/10/2019

> We have observed the images of the 13/10/2019, after an argument We have decided to use the sensors **Orientación** y **Presión**, because these sensors give more understandable information.
> We believe that in the future the sensors may change.

# Remote work 16/10/2019

>We begin the tests to determine the number of clusters.
>We have performed a distortion and silhouette analysis, as well as the execution of the hierarchical algorithm. 
>In the results we can see how a 'k' of 7 or 10, have the best balance.

[--> Orientation sensor MEAN Distorsión](https://drive.google.com/open?id=1PSrTMEDPzDLC7midcXiVlogJFd7O_xKr)

[--> Orientation sensor MEAN Silhouette](https://drive.google.com/open?id=13CvcA4_mCQpsUjZRIfU2lutzrc5kKSSM)

[--> Orientation sensor MEAN Algoritmo Jerárquico](https://drive.google.com/open?id=17aNF4q9u9_uJOvd2s6tpS-gM3cTVUnZn)

[--> Orientation sensor MEAN Gráfica 2D Jerárquico](https://drive.google.com/open?id=1HgMevpZ8_6_6HEKFpOVzRVA-ZVtjoFQJ)

# Remote work 28/10/2019

>We have tried to understand the graph.
>We have identified potential nodes.

[--> Nodes](https://drive.google.com/file/d/1JzQt-GOVg0lxTsM2uKEYauOM7MxIiZXA/view?usp=sharing)

# 31/10/2019

>  
All the members of the group agreed, on deleting the ***Azimuth*** data in our dataset, because it causes too much noise in the graphic interpretation.
By anlalyzing the Distortion and Silhuoutte values for helping us to find a good k-value, it seems that a k-value of 6 is the best. 

[--> Screenshot of the Distortion and Silhuoutte Graphs](https://drive.google.com/open?id=1jQumOPtkowEov7oNd__u-Qgm-yGMK3cY)

[--> Extended detail of the Graphs](https://drive.google.com/open?id=1jaD50EGeyVzXcY2lXFepkyOm2jpaa7nm)

>By choosing a k-value of 6 in k-means we get the next graph.

[--> Graph of clusters with k=6](https://drive.google.com/open?id=1Eq_dRwGoUo4RcNJskaa0W0uienlmPrHb)

>According to our first hypothesis, the (0,0) position tell us that the mobile phone is resting on a horizontal surface (like a table), but if we focus on the center group (colored as pistachio green) is grouping  too many roll values, so that does not fit to the reality, it happens the same with the other groups, they are grouping values in too large areas that can have different interpretations. 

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
