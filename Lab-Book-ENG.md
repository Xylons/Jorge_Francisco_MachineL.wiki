# First meeting 10/10/2019
* 1- Understand the work to do.
* 2- Install the APK "Sensores multiherramienta".
* 3- Select which sensors will be used.

## Understand the work.

> We have studied the statement and We ask the teacher about questions of the statement.

 ## Install the APK "Sensores multiherramienta".

> We have installed the APK "Sensores multiherramienta" which shows the information of the phone's sensors in real-time and represents the data in a graph.

 [--> "Sensores multiherramienta" APK moving imagen 1](https://drive.google.com/file/d/1kBBnKHsH3vNknpqo7u4WVsShyAxn3jnz/view?usp=sharing)

 [--> "Sensores multiherramienta" APK moving imagen 2](https://drive.google.com/file/d/113n_ZyIWCqclprGYxpQZrwUyZlujVodK/view?usp=sharing)

 [--> "Sensores multiherramienta" APK resting imagen 1](https://drive.google.com/file/d/1Fk-ynNVR686a_gv9PkTKJ8mA4tbBpt-y/view?usp=sharing)

 [--> "Sensores multiherramienta" APK resting imagen2](https://drive.google.com/file/d/1mfXvAx301YaD1doBFFZ6fF7RyubWCeId/view?usp=sharing)

 [--> "Sensores multiherramienta" APK by car imagen1](https://drive.google.com/file/d/1KpHv4pc7lMNvyDNeA0cn2U-xSDCQxYjS/view?usp=sharing)

 [--> "Sensores multiherramienta" APK by car imagen2](https://drive.google.com/file/d/1D1gDyLcCX1B19UVj-WR-HRfcl8XYryC5/view?usp=sharing)

>> We have tested various sensors and observed the results of the graph.
>> We have discussed and understood the results obtained.

 ## Select which sensors will be used

 > We have decided to work with the sensors **Gyroscope** y **Barometer**.

### Gyroscope Sensor.

>> We want to discover behavior patterns.

### Barometer Sensor.

>> We want to discover movement patterns.

 ## Start of the filtering params

>> We have defined the use of two Wednesdays, to prevent the sample from being too large.
>> We have begun to talk about the sampling frequency, the ratio of one sample per minute being the first proposal.

----

## Incidence.

> At first, we wanted to work only with the sensor data **Barometer**, but after talking with the teacher we believe that the data in the table may be a single node.

# Remote work 13/10/2019

> The filtering of the first two Wednesday of the dataset has begun (04/05/16 y 11/05/16), and we have displayed the results of different parameters.
> In these tests, the number of samples per time has not yet been filtered and the original data is maintained.

[--> Orientation sensor 3PCA-K-Means](https://drive.google.com/open?id=1yVdZQbraD6_8SP0Q-r9hMHQTspLhJk5_)

[--> Pressure sensor 3PCA-K-Means](https://drive.google.com/open?id=1mw6LR2jV6Cbv1MY4-M2ISJgeW0F781ad)

[--> Gyroscope sensor MEANS 3PCA-K-Means](https://drive.google.com/open?id=1apUPmETOaO7YnQ5xKQaosPf8ZU5A1jjV)

[--> Linear acceleration sensor MEANS 3PCA-K-Means](https://drive.google.com/open?id=13UyoSlqHXQUNFhz4PmXIwELZCVddaDdc)

[--> Acceleration sensor MEANS 3PCA-K-Means](https://drive.google.com/open?id=1ZNeBlsxPFStDETmwoeLFjh5ba3DCzVuw)

# Meeting 14/10/2019

> We have observed the images of the 13/10/2019, after an argument We have decided to use the sensors **Orientation** and **Pressure**, because these sensors give more understandable information.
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
By analyzing the Distortion and Silhuoutte values for helping us to find a good k-value, it seems that a k-value of 6 is the best. 

[--> Screenshot of the Distortion and Silhuoutte Graphs](https://drive.google.com/open?id=1jQumOPtkowEov7oNd__u-Qgm-yGMK3cY)

[--> Extended detail of the Graphs](https://drive.google.com/open?id=1jaD50EGeyVzXcY2lXFepkyOm2jpaa7nm)

>By choosing a k-value of 6 in k-means we get the next graph.

[--> Graph of clusters with k-means and k-value=6](https://drive.google.com/open?id=1Eq_dRwGoUo4RcNJskaa0W0uienlmPrHb)

>According to our first hypothesis, the (0,0) position tell us that the mobile phone is resting on a horizontal surface (like a table), but if we focus on the center group (colored as pistachio green) is grouping  too many roll values, so that does not fit to the reality, it happens the same with the other groups, they are grouping values in too large areas that can have different interpretations. 

>As we can seek-value=6 is not enough to group with precision.

>Watching by a second time the Distortion and Silhuoutte Graphs, we saw that we can see another valid value in k-value=11.

[--> Extended detail of the Graphs](https://drive.google.com/open?id=1sK7ihniQjrqMBlh-gnZv-YGEB3-zvPPy)

> So we decided to assign k-value=11 to check the output. 

[-->  Graph of clusters with k-means and k-value=11](https://drive.google.com/open?id=1B25SWB9PIcnS3ZeeFjoSgWIGvSKOb6an)

> In this case, the groups seem to have been improved, except for the middle part in which we have too many centroids, but we can see those as part of the same group. The only group that doesn't seem to be accurate is the darkest group on the right side. 
 
> In this graph, we can identify the centroids to the naked eye with his label. That way we can analyze each cluster individually. The results of the clustering: 
               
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

# 02/11/2019

Before deciding on the previous clustering results, we tried a couple more methods. Let's see if we could get better clustering results. First, we tried the hierarchical clustering method. We have used it before when we were trying to use 3 variables. After trial and error we decided on a cut, that left us with 11 clusters:

[--> hierarchical 2D](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master//Screencaps/Hierarchical2D11clusters.png)

[--> hierarchical Results](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Hierarchical2D11clustersResults.png)

We could see some improvement on the top right of the graph. But there were some strange clusters that we couldn't make any sense of, so we keep the K-means results.

After the Hierarchical tests, we moved on to DBScan. In this case, we also tested the 3 variable variant of our study. Given the nature of DBScan to group by proximity, we hoped that it would adapt better to our data. After some fine-tuning of the DBScan parameters, we found eps=35, MinPts=7 and Manhattan distance as the metric, to be the best parameters. (Some of these tests were made without normalization, as we found it easier to visualize. Which is not the right way to do it). 

[--> DBScan 3D](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/DBScan3D-35-7-Man.png)

Some of the clusters were very promising, as they adapted to the Azimut value well, but there were plenty of clusters that didn't make much sense. Finally, we tried this method with the Pitch and Roll attributes, and we settle for eps=8, MinPts=7 and Manhattan distance as the metric.

[--> DBScan 2D](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/DBScan2D-7-8-Man.png)

We get some defined clusters with too much data getting left out as outliers. We won't be using this result for the final interpretation.

Before we conclude with the final interpretation, we did a brief analysis of the outliers found in the data. For this test, we used the Outlier detection with Local Outlier Factor.

[--> LOF analysis](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Outliers_neig=20.png)

We can see the bottom left value as a clear candidate for an error. The small cloud of circles on the bottom right and the big circles on the top right appear to be weird positions.

# Data Interpretation

> We decided to unify the nodes 1,4 and 6 because we believe that they belong to the same group..
Here we have a graphic interpretation of the mobile position and our thoughts of possible meaning.

[--> Node 0](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%200.png)

> The user can be making a facetime call, taking a picture or watching a video on landscape mode...

[--> Nodes 1, 4 y 6](
https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%201.png)

> The user has the device charging or resting on a straight surface.

[--> Node 2](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%202.png)

> The user has the device resting on a straight surface, but facing down. This can be because the user has the phone on no disturb mode.

[--> Node 3](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%203.png)

> The user has the device resting on a straight surface, but facing upward.

[--> Node 5](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%205.png)

> The user is looking at the device as usual, vertically and parallels to his face..

[--> Node 7](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%207.png)

> The user could be watching the device in vertical mode lying on a sofa, or in a bed.

[--> Node 8](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%208.png)

> The user could be watching the device in horizontal mode lying on a sofa, or in a bed.

[--> Node 9](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%209.png)

> The user could be watching the device in vertical but it is holding the device with his hands under his shoulders.

[--> Node 10](https://github.com/Xylons/Jorge_Francisco_MachineL/blob/master/Screencaps/Label%2010.png)

> The user could be watching the device in vertical mode lying on a sofa, or in a bed.