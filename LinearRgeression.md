LinearRegression is a simple model which attempts to build relationships between a dependent variable and single independent variable  <br>                                                                                           </br>
We usually write  linear regression line in the form Y = b0 + b1X,
  where X is the explanatory variable and <br>                                                                       </br>
  Y is the dependent variable. <br>                                                                                 </br>
The slope of the line is b1, and b0 is the intercept (the value of y when x = 0).<br>                                </br>    
for examples, we can estimate the salary of the person using YearsExperinces and import and data and did some preprocessing on that  <br>                                                                                          </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/linear/documentation/dataset.PNG]]
<h3>Indepedent variable, X</h3>
YearsExperince

<h3>dependent variable, Y</h3>
Salary <br></br>
Here we are trying to find the regression between those two variables before that I did some preprocessing
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/linear/documentation/preprocessing.PNG]]<br> </br>
I split them into test and train set to build the regression model

[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/linear/documentation/spliting.PNG]] <br></br>
Now its time to build the regression model, with sklearn library and class I used here is LinearRegression class
from sklearn.linear_model import LinearRegression <br></br>
regressor = LinearRegression()<br>                                                                                   </br>
regressor.fit(train_X,train_Y) <br>                                                                                  </br>
I build regressor for the train data with use of both dependent variables and Independent variables
With regressor, I try to predict the test values of salary with test values of YearsExperince
#predicting the new observation
y_pred = regressor.predict(test_X)<br>                                                                               </br>
Now I am plotting the regression model using matplotlib.pyplot library <br>                                          </br>
<h3> code</h3>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/linear/documentation/ploting.PNG]]

we need to scatter the train set in the graph <br>                                                              </br>
Now plot the line regression line with x_train and x_predicted values from the regeressor<br>                   </br>
and we need to label according to the need
and similar steps were followed even to plot the test values
below is the output
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/linear/documentation/output.PNG]]



