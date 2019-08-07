## Correlation
Correlation refers to the relationship between two variables and how they may or may not
change together. The most common method for calculating correlation is **Pearson’s Correlation Coefficient**
, that assumes a normal distribution of the attributes involved. 

`correlation == -1: negative correlation`

`correlation ==  1: positive  correlation`

`correlation ==  0: no  correlation`

 Some machine learning algorithms like linear and logistic regression can suffer poor performance if there are highly correlated attributes in your dataset.

## Skew of Univariate Distributions
Skew refers to a distribution that is assumed Gaussian (normal or bell curve) that is shifted or squashed in one direction or another. Many machine learning algorithms assume a Gaussian distribution. Knowing that an attribute has a skew may allow you to perform data preparation to correct the skew and later improve the accuracy of your models. 

## Rescale Data
When data is comprised of attributes with varying scales, many machine learning algorithms can benefit from rescaling the attributes to all have the same scale. Often this is referred to as **normalization** and attributes are often rescaled into the range between **0 and 1**. 

This is useful for optimization algorithms used in the core of machine learning algorithms like gradient descent. It is also useful for algorithms that weight inputs like **regression** and **neural networks** and algorithms that use distance measures like **k-Nearest Neighbors**. 

##  Standardize Data
Standardization is a useful technique to transform attributes with a Gaussian distribution and
differing means and standard deviations to a standard Gaussian distribution with a mean of
0 and a standard deviation of 1. It is most suitable for techniques that assume a Gaussian
distribution in the input variables and work better with rescaled data, such as linear regression,
logistic regression and linear discriminate analysis.