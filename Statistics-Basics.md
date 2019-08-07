## Correlation
Correlation refers to the relationship between two variables and how they may or may not
change together. The most common method for calculating correlation is **Pearson’s Correlation Coefficient**
, that assumes a normal distribution of the attributes involved. 

`correlation == -1: negative correlation`

`correlation ==  1: positive  correlation`

`correlation ==  0: no  correlation`

 Some machine learning algorithms like linear and logistic regression can suffer poor performance if there are highly correlated attributes in your dataset.

## Skew of Univariate Distributions
Skew refers to a distribution that is assumed Gaussian (normal or bell curve) that is shifted or
squashed in one direction or another. Many machine learning algorithms assume a Gaussian
distribution. Knowing that an attribute has a skew may allow you to perform data preparation
to correct the skew and later improve the accuracy of your models. 