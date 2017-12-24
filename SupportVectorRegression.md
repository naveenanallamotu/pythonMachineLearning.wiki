Support Vector Regression is one of the non-linear regression models, which has low bias and high variance  it is well suited for the prediction of the value rather than inference<br>                                                     </br>
I used the 'rbf' kernel to implement SVR apart from we are having <br>                                               </br>
Implementation.<br>                                                                                                  </br>
The data I took is salary database of the company. It consists of the position of employee and their salary with data I am trying to predict the salary of an intermediate level employee salary. who is having the 6.5 years of experience.
As I took the very small dataset, Splitting of data into test and train sets.<br>                                    </br>                                            
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/data.PNG]]
It has many unnecessary columns so only One level and it has <b>Independent variable</b><br>                        </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/independent.PNG]]<br>                                                                                                               </br>
<b> dependent variable</b><br>                                                                                       </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/polynomialRegression/documentation/dependent.PNG]]
As many other regression algorithms, this Support vector didn't scale the values itself so we scale them explicitly
<br>                                                                                                              </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/SupportVectorRegression/documentation/scaledX.PNG]]
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/SupportVectorRegression/documentation/scaledY.PNG]]
Now we need to apply the regression to the following is the code <br>                                               </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/SupportVectorRegression/documentation/code.PNG]]

Predicting the value of the 6.5 years.<br>                                                                          </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/SupportVectorRegression/documentation/perdicted%20value.PNG]] <br>                                                                                                    </br>
visualizing the results of the regression<br>                                                                       </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/SupportVectorRegression/documentation/graph.PNG]]






