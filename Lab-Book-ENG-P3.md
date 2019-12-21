# First meeting 11/14/2019
* 1- Understanding the practice statement.
* 2- Installation of the necessary tools to carry out the practice.
* 3- Download the necessary material for the practice.
> The KNN methods defined in the Google Colab have been implemented in Visual Studio [KNN - Classification - Iris DataSet.ipynb](https://colab.research.google.com/drive/1_fkYEDwrW_crdum8LRUs0p3uxFmeMko#scrollTo=Qw1rvr-v5dy5) 
> The correct functioning of the implemented methods has been tested.
## Conclusion.
> Based on the confusion matrix, the algorithm always detects that an attack is not happening, because the number of attacks is much lower than the number of non-attacks.
> After discussing it in class, the teacher offers us several options (These options will be assessed after the first iteration in the *** Improvement *** phase).
>> Take the upper and lower immediate samples of the attacks. <br>
>> Clustering. <br>
>> Reduce the number of no attacks.
# Class work 11/21/2019
> The representation of the parameterization graph has been understood.
## Mistakes
> In the parameterization chart, each member of the group had different results.
> We solve this problem by setting the parameter *** random_state = 999 *** in the function *** train_test_split ***, so that the same graph appears to all partners.
# Remote work 12/08/2019
> The practical part of DT Spark has begun, the examples made in class have been studied and have been selected which are believed to be applicable to practice. <br>
> The ramdom forest has been executed and it has been concluded that it is not useful.
# Class work 12/12/2019
> The decision tree and the confusion matrix have been made in *** Spark ***.
> For the improvement of .csv the number of attacks has been increased by taking in the .csv of the first practice the 10 upper and lower immediate values of an attack, and to reduce non-attacks we use two forms. <br>
>> 1- Reduce the number of samples by reducing the interval. <br>
>> 2- Clustering and take the centroids as values.
## Mistakes
> At first it was not possible to show the confusion matrix in the *** Spark ***, to solve this problem it is necessary to perform a cast to the table *** Attacks *** a double. <br>
Once the confusion matrix was achieved, we saw that because there are few attacks, there was no attack in the test between the train / test division. <br>
# Remote work 12/16/2019
> The problem of the division between train / test with 0 attacks in test has been solved, dividing the original csv in 2, one for all attacks and the other without attacks. Once we have the separated csv we make the division of 0'8 for train and 0'2 for test in each dataset respectively and then join them. This way we make sure we have the same number of attacks respectively as in the original. <br>
> The operations of *** KNN *** and *** Spark *** to the .csv already improved have been carried out, the results obtained in comparison to the .csv without improvement have been discussed.
