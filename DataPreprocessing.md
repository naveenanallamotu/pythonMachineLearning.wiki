Data Preprocessing is a very essential and important step to be performed on the raw data and for the better results from the machine learning algorithm we build.
With this Preprocessing, we transform the data into a format that will be more easily and effectively processed for the purpose of the user
I perform the following steps 
I took the data set with four column country and Age, salary, purchased
<h4>Independent varibles</h4>
Country, age, and salary 
<h4>Dependent varible</h4>
Purchased is the dependent variable and we need to find the correlation between the independent variable and dependent variable to add some leverage to business but before doing that we need to preprocess data to have effective results. the following steps
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/dataset.PNG]]
<h1>Data cleaning</h1>
In real-world data comes with lot of missing values and we need to fill the missing values to get the better results
* some will thinks of deleting the missing values rows but I believe that deleting the rows will result in loss of data.
In above dataset, we have missing values in Salary and Age. to fill I use the <h4>Imputer</h4> class from sklearn.preprocessing library
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/miss.PNG]]
<h1>Data Integration</h1>
We need to encode the categorical data into numerical values so that it can be understandable by the machine learning algorithms in computing
First we need to numerical values by <h4>LabelEncoder</h4> and then to dummy variable by using <h4>OneHotEncoder</h4>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/encoding.PNG]]
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/cateo.PNG]]
<h1>Data Spliting</h1>
To avoid overfitting we divide the data into train and test set I used the <h4>train_test_split</h4> class from <h4>cross_validation</h4?
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/scale%20and%20split.PNG]]
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/xtest%20train.PNG]]
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/xtest%20train.PNG]]
<h1>Feature scaling</h1>
Feature scaling is a method used to standardize the range of independent variables or features of data. In data processing, it is also known as data normalization and is generally performed during the data preprocessing step
To do that I used <h4>StandardScalar</h4> class 
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/scale%20and%20split.PNG]]
<h3>Trained scaled image</h3>

[[![](https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/scale%20and%20split.PNG)]]
<h3> Test scaled  images </h3>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/DataPreprocessing/documentation/scaled2.PNG]]


  