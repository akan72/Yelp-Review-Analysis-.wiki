In order to measure the success of restaurants, we partitioned the star ratings into two categories: ≤ 3.5 stars, or > 3.5 stars. ≤ 3.5 stars are restaurants that we will classify as “unsuccessful”, and > 3.5 stars are restaurants we will classify as “successful”.

We used K-means clustering to test whether dividing the data into two categories was viable.

Next, we ran three classification models on our data:
1. Logistic Regression
2. Quadratic Discriminant Analysis
3. Naive Bayes

Lastly, we ran a decision tree and random forest model.

## K-Means Clustering
We decided to visualize the effectiveness of our choice by plotting the “elbow curve”
method discussed in class, graphing the total within sum of squares (WSS) error vs. number of clusters K from 1 to 5. The elbow value on this plot occurred at K = 2, confirming that the optimal number of clusters was indeed 2.

![Kmeans Elbow Plot](https://github.com/akan72/Yelp-Review-Analysis-/blob/master/images/elbowplot.png) 

 Splitting the data into 5 discrete categories would be difficult, because we would have to assign an even more arbitrary mapping to the rating values that occurred between whole numbers of stars (reviews in the dataset took on real values). Reviews at the lower end of the scale were likely to be more emotionally-charged responses, and we decided that a potential restaurant owner cared less about individual review semantics and more about a general distinction between “good” and “bad.”

## Logistic Regression
Logistic regression is a classification method for binary response variables that models
the probability of an observation being in either class. For the purposes of this project, we decided to predict the probability of whether a restaurant will be a successful restaurant (i.e. average rating is greater than 3.5 stars) or a unsuccessful restaurant (i.e. average rating is less than 3.5 stars).
After training the model, we had a test error rate of 38.99%. While this seemed fair, upon inspecting the confusion matrix, we noticed that the model predicted most restaurants to be successful restaurants – meaning many poor restaurants were classified incorrectly. This may be problematic for new restaurant owners as they might develop misinformed expectations of high performance when, in reality, they are set up for failure.

![Log Reg](https://github.com/akan72/Yelp-Review-Analysis-/blob/master/images/logreg.png)
    
## Quadratic Discriminant Analysis
Quadratic discriminant analysis, or QDA, is an extension of linear discriminant analysis,
which uses the Bayes theorem for classifying observations. We decided QDA was the better approach because it is more flexible and relaxes many assumptions. The assumptions we made were:
1. The observations were drawn from a Gaussian distribution,
2. Each class has its own covariance matrix, and
3. The classification boundary is nonlinear.

Additionally, the training set was large, meaning QDA would most likely yield more accurate results.
The test error rate was 40.60%, which was slightly higher than the error for a logistic regression. However, we decided QDA was the better model because it did a much better job of identifying restaurants that were unsuccessful. Hence, as a new restaurant owner, it would be more beneficial to think it would be unsuccessful and make improvements than think it was successful and suffer in the long run.

![QDA](https://github.com/akan72/Yelp-Review-Analysis-/blob/master/images/qda.png)

## Naive Bayes
Naive Bayes is a classification methods that we did not learn in STOR 565, but decided
to implement it. Naive Bayes simply assumes that the predictors are all independent of one another, and uses Bayes theorem to calculate the probability that a certain observation will fall within a certain category.
We saw this as a good fit, given we were performing classification. When we ran our model, we noticed that all of our observations were being classified as a “successful” restaurant. We then tweaked our sample size and saw that all observations were being classified as “unsuccessful”. We concluded that this was simply because the model was not able to distinguish the attributes that classified a restaurant as successful or unsuccessful, and thus took the majority that the training data was classified by. In the discussion part of this work, we discuss the steps we can take to enable Naive Bayes to classify this data set more accurately.

![naivebayes](https://github.com/akan72/Yelp-Review-Analysis-/blob/master/images/naivebayes1.png)

## Decision Trees
We decided to try and implement several tree-based methods because of their increased interpretability. Without any additional pruning or other modifications to our dataset, our decision tree model split the data into the two classes with 3 different terminal nodes. The two features that our model decided to split on were the number of reviews that a business had and whether or not it was a fast food business.

![decisiontree](https://github.com/akan72/Yelp-Review-Analysis-/blob/master/images/decisiontree.png)

  The selection of these two features can provide some insight into performance of restaurants based on their type and age/popularity, as evidenced by number of reviews. If a business has a large number of reviews, or a smaller number and is not fast food, then it will likely be rated well. If it has a low number of reviews and is fast food, then it will likely be rated poorly.
These insights could be due to the fact that high amounts of competition within the restaurant industry ensure that only those with good service and food (and therefore a good rating) survive enough to have a large number of reviews. Because fast food restaurants often
privilege quick service and low prices over quality, they are likely to be rated worse; this only gets worse if a small number of reviews exist and bad reviews are less likely to be balanced out by good ones.

## Random Forest
Additionally, we applied a Random Forest model to classify reviews within our dataset.
Unfortunately, similarly to Naive Bayes, this model performed clustering to the majority class of observations. The cause of this may be due to the selection of the √p models that the model decided to predict upon. The test error for models that classify based upon the majority class can be very deceptive in terms of test error. Because our data had a more reasonable split closer to 50/50 for each class, the test error was close to 50%. If the split was more uneven, say 85/15, and we had not verified results by checking the confusion matrix, we could have come to a false conclusion that such models perform better than some of our earlier models.
