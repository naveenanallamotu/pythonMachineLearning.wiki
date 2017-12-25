It is an unsupervised learning used to categorize the data without knowing the what type of category we are making.
k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster.

Mall_customer database consist o information about their gender and annual income and age and the company calculated the spending score of a customer based on frequency and amount spend while shopping. Now we need to divide the customers into groups for their having different types of marketing strategies for each group to add leverage to the business and wise spend of marketing money.<br>                                                                                     </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/HierarchicalClustering/documenttation/data.PNG]]
<br>                                                                                                                </br>
Features consider for building the model;<br>                                                                       </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/HierarchicalClustering/documenttation/features.PNG]]
<br>                                                                                                                 </br>
And it is unsupervised learning we don't know what is an optimal number of clusters to divide the data.
To find the optimal number of cluster, we need to build the elbowgraph.<br>                                          /br>                                                                   
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/Kmeans/documenttation/elbowgraph.PNG]]<br>                                                                                                             </br>
From this, I concluded 5 is the optimal number of clusters
code is<br>                                                                                                          </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/Kmeans/documenttation/code.PNG]],br>          </br>
Then we have a dataframe with clusters number for corresponding index<br>                                           </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/Kmeans/documenttation/cluster_data.PNG]]<br>  </br>
visualing the clusters
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/Kmeans/documenttation/graph.PNG]]
