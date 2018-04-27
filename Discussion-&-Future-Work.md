## Discussion
After running our models on the test set, we received test errors of 38.99% for Logistic Regression, 40.60% for Quadratic Discriminant Analysis, and 48.94% for Naive Bayes. For Phoenix, QDA performed better in predicting unsuccessful restaurants while logistic regression predicted successful restaurants better. Naive Bayes predicted to the majority class. From a business perspective, it could be beneficial to use the QDA model since it is better to see if you’re more likely to be a poorly-rated restaurant that way you can take those results and improve your restaurant features and overall rating. Below is a chart of how our methods compare.

![testerrors](https://github.com/akan72/Yelp-Review-Analysis-/blob/master/images/testerrors.png)

We were able to find important predictors from the Logistic Regression model (predictors with p-value < 0.05), which are the  reviewCountBusiness, avgDaysSinceJoined, isFastFood, isAsian, isAmerican, isBreakfast  variables. The review count, average days since joined, Asian
cuisine or not, breakfast or not, all contribute positively to the good rating, but if a restaurant serves fast food or American food, it negatively impacts a restaurant’s rating.

## Future Work

We are able to conclude that these results hold in Phoenix, and cannot be extrapolated to other cities such as New York or Los Angeles. This is simply because customer’s standards vary across city.

To remedy Naive Bayes, we could perform sentiment analysis on the text. Further we could map specific keywords such as “great” or “tasty” to a successful restaurant and words such as “poor” or “nasty” to an unsuccessful restaurant. The initial steps for this would be to first make a dictionary of “keywords” we would like to use. This would involve deleting common words such as “the” or “and” in the preprocessing stage. Then, the model could use the existing words in the dictionary to help classify and hopefully increase the correct classification rate.

We would like obtain more data on specific business attributes as it can define a restaurant’s rating, such as cleanliness, service, chef, etc. The initial Yelp dataset provided a table of business attributes, however, majority of the table were NA values. Perhaps certain attributes are significant of the distinguishment between highly-rated and poorly-rated restaurants. Similarly, we would like demographic data at a more detailed level like census tracts. With only 119 different ZIP codes, we only had 119 different rows of demographic statistics, making it difficult for any of the demographic statistics to be significant when predicting rating. With more unique data points, we could see the business’ true target market and consequently discover the true effect of demographics on how well certain types of restaurants are rated.

Additionally, we would like to create a new metric of success rather than just star rating, because star rating loops all restaurants under one category, while we know the restaurants vary from fast food to Michelin-starred restaurants. This will allow us to better gauge a business’s success and provide a control for restaurants.

