# Getting the Data

Our data was derived from two main sources. The first source was the Yelp Challenge Dataset. It consisted of 5.2 million reviews from 174,000 cities in 11 metropolitan areas across the U.S and Canada. It was spread across seven tables, some at the business level, some at the user level, and one at the review level. The three tables we decided to use were:
1. yelp_business , containing the name, location, stars, number of reviews, categories and attributes of each business;
2. yelp_user , which has the properties of each user, including their review count, the types of votes they have sent, and compliments received; and
3. yelp_review , which has a row with text of each review and the stars given.

The second source was census demographic data pulled from  SimplyAnalytics . Through the platform, we created a 30 mile radius around Phoenix, Arizona and retrieved data for all the ZIP codes in the data. We included the population, racial distribution, age distribution, median income, and percent with a Bachelor’s degree for each ZIP code. We decided to isolate our data to only one city because every city varies in factors that would lead to better restaurant reviews. We chose Phoenix specifically because it was the largest city represented with a mainly local market for its restaurants. Las Vegas was the largest overall, but it had too many confounding factors, such as the large tourist population and geographic concentration.
We then had to aggregate the reviews, user, business, and demographic data by business ID to form one coherent table. To do this, we first merged all the tables together by business ID, and demographics by ZIP code, creating a data frame with each row being a review with all the
details of the location, business, and user. This provided us all the data to condense the table into having one row for each business. Examples of aggregated variables are:
* avgUserPastReview : Average stars given by the user in past reviews
* avgReviewStars:  Average stars for restaurant aggregated from review level (more precise
than 0.5-rounded measure given)

We further created binary variables based on string detection of keywords in the ‘categories’ field of the business. Examples include  isFastFood, isItalian, isHispanic,  etc. All these variables were value 1 in the range of 10% to 35% of the dataset. In the end, the data had 8742 rows for unique businesses, with 48 variables and data from 119 unique ZIP codes.
We created a correlogram with some of our demographic and food category variables, shown below.

![Correlogram](https://github.com/akan72/Yelp-Review-Analysis-/blob/master/images/Screen%20Shot%202018-04-27%20at%2010.23.51%20AM.png)

Many of the demographic variables are heavily correlated with each other as expected, such as  medianIncome ,  percBachelors , and the racial distribution variables. The binary cuisine variables are only loosely correlated with each other and demographics, implying they are viable predictors. We decided to use median income as a proxy for all demographic statistics to see the underlying distribution.

![Demographics](https://github.com/akan72/Yelp-Review-Analysis-/blob/master/images/Screen%20Shot%202018-04-27%20at%2010.29.56%20AM.png)

  The left histogram displays the distribution of median income across ZIP codes, It is approximately normal, showing the wide range of demographics represented in the Phoenix area. On the right is the distribution of the response variable, average review stars. It is slightly skewed towards 3 and 4 stars, with the median being around 3.5 stars.
