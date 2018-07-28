### Name:Naga Sirisha Sunkara
### Class ID:21
### Team ID:5
### Technical partners details:
### Name:Vinay Santhosham
### Class ID:17

[Source Code Link:](https://github.com/sirisha1206/Spark/tree/master/Lab/Lab4/Source)
[Video Link](https://youtu.be/weXBlBiMOWs)

## Objective:
The objective of this assignment is to compare the different machine algorithms like naive bayes,decision tree ,random forest algorithms and perform the word count on twitter data analysis in apache spark.

## Task 1: Comparison of different machine learning algorithms

For implementing we used immunotherapy dataset.

We have trained the models on columns like age,area and induration diameter and predicted the output.

### Dataset:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/dataset.PNG)

### Naive Bayes Algorithm:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/code_nb.PNG)

### Output for 80% Training and 20% testing data:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/nb_8_2.PNG)

### Output for 70% training data and 30% testing data:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/nb_7_3.PNG)


### Decision Tree Algorithm:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/code_dt.PNG)

### Output for 80% Training and 20% testing data:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/dt_8_2.PNG)

### Output for 70% training data and 30% testing data:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/dt_7_3.PNG)

### Random Forest Algorithm:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/code_rf.PNG)

### Output for 80% Training and 20% testing data:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/rf_8_2.PNG)

### Output for 70% training data and 30% testing data:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/rf_7_3.PNG)

### Observations:

Among the different machine learning algorithms for immunotherapy dataset,we have got the best accuracy for decision tree algorithm of 0.69.
Decision tree algorithm handle missing values as easily as any normal value of the variable.Decision tree algorithm run fast even with lots of observations and variables and trees can be used for supervised and unsupervised learning.


## Task 2: Word count of twitter data in Apache Spark

1.For getting the consumer key , consumer secret ,access token and access token secret ,log in to the apps.twitter.com and create an application and there we can find our access keys and tokens.

2.Using the python tweepy module we have collected the twitter data on different emotions like sad,happy,joyful,etc..,

3.save the tweets into a text file and load it into the hdfs file system.

4.Perform the map reduce steps for word count and save them into a data file.

### Generating keys and tokens in twitter:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/keys_tokens.PNG)

### Python code for collecting twitter data:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/tweets_clctn_code.PNG)

### Tweets collected:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/tweets_data.PNG)

### Steps to be performed in spark shell:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/wc_spark_steps.PNG)

### Commands to be performed for loading the dataset into the hdfs file system and getting the wordcount output directory:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/hdfs_steps.PNG)

### Word count output:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab4/Documentation/wc_spark_output.PNG)

