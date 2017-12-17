Data Preprocessing is a very essential and important step to be performed on the raw data and for the better results from the machine learning algorithm we build.
With this Preprocessing, we transform the data into a format that will be more easily and effectively processed for the purpose of the user
I perform the following steps 
I took the data set with four column country and Age, salary, purchased
 <br> </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/dataset.PNG]]
<h4>Independent varibles</h4>
Country, age, and salary 
<h4>Dependent varible</h4>
Purchased is the dependent variable and we need to find the correlation between the independent variable and dependent variable to add some leverage to business but before doing that we need to preprocess data to have effective results. the following steps
<h1>Data cleaning</h1>
In real-world data comes with lot of missing values and we need to fill the missing values to get the better results
* some will thinks of deleting the missing values rows but I believe that deleting the rows will result in loss of data.
In above dataset, we have missing values in Salary and Age. to fill I use the <b>Imputer</b> class from sklearn.preprocessing library
 <br> </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/miss.PNG]]
<h1>Data Integration</h1>
We need to encode the categorical data into numerical values so that it can be understandable by the machine learning algorithms in computing
First we need to numerical values by <b>LabelEncoder</b> and then to dummy variable by using <b>OneHotEncoder</b>
 <br> </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/encoding.PNG]]
 <br> </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/cateo.PNG]]
<h1>Data Spliting</h1>
To avoid overfitting we divide the data into train and test set I used the <b>train_test_split</b> class from <b>cross_validation</b>
 <br> </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/Z.PNG]]
 <br> </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/X.PNG]]
 <br> </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/y.PNG]]
<h1>Feature scaling</h1>
Feature scaling is a method used to standardize the range of independent variables or features of data. In data processing, it is also known as data normalization and is generally performed during the data preprocessing step
To do that I used <b>StandardScalar</b> class
<br> </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/Z.PNG]]
<h3>Trained scaled image</h3>
 <br> </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/scaled.PNG]]
<h3> Test scaled  images </h3>
 <br> </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/scaled2.PNG]]


  