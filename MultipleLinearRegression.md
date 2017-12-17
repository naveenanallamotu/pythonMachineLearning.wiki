Multiple linear regression is all extension to simple linear regression instead of one independent  variable we are having  multiple independent variables
Equation modifies into 
Y= b0 + b1X1 + b2X2.............bnXn<br>                                                                            </br>
To build this model we are having different techniques
* All-In
* Forward selection
* Backward Elimination
* Bidirectional Elimination
* Score comparison
Here I choose Backward Elimination to implement multiple linear Regression
<h3>Implementation</h3>
Importing the data set I choose the Startups dataset
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/dataset1.PNG]]
<h3>Independent variable X</h3>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/indepe.PNG]]
<h3>Dependent variable Y </h3>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/dependent.PNG]]
<h3>Encoded them into dummay variable</h3>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/dummyvariable.PNG]]
To avoid dummy variable trap we need to remove one dummy variable<br>                                               </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/dummy.PNG]]
<b>code</b>
[[Multiple linear regression is all extension to simple linear regression instead of one independent  variable we are having  multiple independent variables
Equation modifies into 
Y= b0 + b1X1 + b2X2.............bnXn<br>                                                                            </br>
To build this model we are having different techniques
* All-In
* Forward selection
* Backward Elimination
* Bidirectional Elimination
* Score comparison
I just run the simple regression on th e equation and predicted the values and comparing values
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/result.PNG]]
then I run the backward elimination.
Here I choose Backward Elimination to implement multiple linear Regression
<h3>Implementation</h3>
Importing the data set I choose the Startups dataset
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/dataset1.PNG]]
<h3>Independent variable X</h3>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/indepe.PNG]]
<h3>Dependent variable Y </h3>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/dependent.PNG]]
<h3>Encoded them into dummay variable</h3>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/dummyvariable.PNG]]
To avoid dummy variable trap we need to remove one dummy variable<br>                                               </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/dummy.PNG]]
<b>code</b><br>                                                                                                     </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/preprocessing.PNG]]
<h3>Adding constant</h3>
In python, the statsmodel library doesn't include the constant so we need to add the extra column with ones in that
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/addingX0.PNG]]
I divided them into test and train sets
I run the regression model on trainset 
<b>code</b>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/code.PNG]]
Here with summary The I check the Lower the p values higher the Significant values.
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/summary.PNG]]
After backward elimination, I found that R&D&spend is the siginificant variable 
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/multipleRegression/documentation/summary.PNG]]
