<h3> polynomialRegression </h3>
It is a form of linear regression which given the relationship between the response(y) variable and the predictor but in this case, the  y is modeled as cubic or nth order degree.

the equation is followed as

Y = b0 +b1X +b2X^2 +b3X^3.........bkX^k
with this improvement, we reduced the bais....(linear regression) so that we have better results than linear regression.

Implementation.
The data I took is salary database of the company. It consists of the position of employee and their salary with data I am trying to predict the salary of an intermediate level employee salary. who is having the 6.5 years of experience.

As I took the very small dataset, Splitting of data into test and train sets.
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/data.PNG]]
It has many unnecessary columns so only One level and it has <b>Independent variable</b>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/independent.PNG]]
<b> dependent variable</b>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/dependent.PNG]]
for polynomial regression, we need to multiple x^2 and X^3 values to the equation after that the dataset becomes as follow
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/polynomialFeatures.PNG]]
Now we need to apply the regression to the following is the code 
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/polynomailRe.PNG]]

Predicting the value of the 6.5 years.
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/predicting.PNG]] 
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/perdictedvalues.PNG]]
Comparing the visual graph of both linear and polynomial regression
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/graph.PNG]]





