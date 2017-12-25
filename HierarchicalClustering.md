Hierarchical clustering is a method of cluster analysis which is used to categorize the data into a hierarchy of clusters. Strategies for hierarchical clustering generally fall into two types
Agglomerative: This is a "bottom-up" approach: each observation starts in its own cluster, and pairs of clusters are merged as one moves up the hierarchy.
Divisive: This is a "top-down" approach: all observations start in one cluster, and splits are performed recursively as one moves down the hierarchy.

I took agglomerative method to implement the agglomerative method
Mall_customer database consist o information about their gender and annual income and age and the company calculated the spending score of a customer based on frequency and amount spend while shopping. Now we need to divide the customers into groups for their having different types of marketing strategies for each group to add leverage to the business and wise spend of marketing money.

[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/HierarchicalClustering/documenttation/data.PNG]]
<br>                                                                                                                </br>
Features consider for building the model;<br>                                                                       </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/HierarchicalClustering/documenttation/features.PNG]]
<br>                                                                                                                 </br>
And it is unsupervised learning we don't know what is an optimal number of clusters to divide the data.
To find the optimal number of cluster, we need to build the dendrogram.<br>                                          /br>                                                                   
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/HierarchicalClustering/documenttation/dendrogram.PNG]]<br>                                                                                                             </br>
From this, I concluded 5 is the optimal number of clusters
code is<br>                                                                                                          </br>
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/HierarchicalClustering/documenttation/code.PNG]]
Then we have a dataframe with clusters number for corresponding index
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/HierarchicalClustering/documenttation/prediction.PNG]]
Visualizing the cluster
[[https://github.com/naveenanallamotu/pythonMachineLearning/blob/master/HierarchicalClustering/documenttation/graph.PNG]]


