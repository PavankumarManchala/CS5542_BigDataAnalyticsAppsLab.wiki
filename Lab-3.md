# CS5542 Big Data Analytics and Apps Lab assignment 3
## By:
Pavankumar Manchala
Class Id: 16
Team: 5

## Objectives:
1. Image Caption Generation.
2. Data analysis using Unsupervised learning.

Platforms used:
1. Pycharm
2. IntelIJ

Packages Installed:
1. opencv-python
2. numpy
3. nltk
4. matplotlib
5. Tensorflow
6. Show and tell model
7. PIL
8. BLEU score
9. logging
10. Heapq

### Task 1:
Generating captions for our own dataset using show and tell model.
Reporting accuracy in BLEU, CIDER, METEOR and ROGUE measures.

The SBU dataset has flexibility for data and contains caption and image URL files.

Show and tell model creates captions for the dataset. The output is as follows:
![](https://github.com/PavankumarManchala/CS5542_BigDataAnalyticsAppsLab/blob/master/Lab3/Documentation/Caption%20generator/output.PNG?raw=true)

The screenshots of show and tell model as follows:
Requirements:
![](https://github.com/PavankumarManchala/CS5542_BigDataAnalyticsAppsLab/blob/master/Lab3/Documentation/Caption%20generator/requirements.PNG?raw=true)

Model funct:
![](https://github.com/PavankumarManchala/CS5542_BigDataAnalyticsAppsLab/blob/master/Lab3/Documentation/Caption%20generator/model_func.PNG?raw=true)

Beam size:
![](https://github.com/PavankumarManchala/CS5542_BigDataAnalyticsAppsLab/blob/master/Lab3/Documentation/Caption%20generator/Beam%20size.PNG?raw=true)
The Beam size is 4, so 4 captions for each image generated.

Caption generator:
![](https://github.com/PavankumarManchala/CS5542_BigDataAnalyticsAppsLab/blob/master/Lab3/Documentation/Caption%20generator/Bleu_code.PNG?raw=true)

### Task 2:
Data analytics using unsupervised learning.
Clustering mechanisms used like KMeans and EM clustering data into clusters respectively.

Result of KM_Clustering:
![](https://github.com/PavankumarManchala/CS5542_BigDataAnalyticsAppsLab/blob/master/Lab3/Documentation/Data%20Analytics/kM_clustering_output.PNG?raw=true)

Result of EM_Clustering:
![](https://github.com/PavankumarManchala/CS5542_BigDataAnalyticsAppsLab/blob/master/Lab3/Documentation/Data%20Analytics/EM_clustering_output.PNG?raw=true)

Code for KM_Clustering:
The input data and hadoop property are initialized.
![](https://github.com/PavankumarManchala/CS5542_BigDataAnalyticsAppsLab/blob/master/Lab3/Documentation/Data%20Analytics/kM_clustering.PNG?raw=true)

The code represents pushing captions into hash map and then clustering them accordingly, values are saved in .csv file.
![](https://github.com/PavankumarManchala/CS5542_BigDataAnalyticsAppsLab/blob/master/Lab3/Documentation/Data%20Analytics/kM_clustering1.PNG?raw=true)