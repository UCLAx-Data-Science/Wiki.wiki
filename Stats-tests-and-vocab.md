# When, ## Why, ### and How. to use different tests in R and python
** I am currently editing**

----------------------------
Tests of normality

*1. Summary /:The Shapiro–Wilk test tests the normality of a given distribution.
Shapiro Wilk effectively compares two estimates of variance; 

The null-hypothesis of this test is that the population is normally distributed. Thus, if the p-value is less than the chosen alpha level **α**, then the null hypothesis is rejected and there is evidence that the data tested are not from a normally distributed population; in other words, the data are not normal.


In R
>$ shapiro.test(ItemName) 
Sample output
                 In PYTHON
>>> from scipy import stats
>>> np.random.seed(12345678)
>>> x = stats.norm.rvs(loc=5, scale=3, size=100)
>>> stats.shapiro(x_array_like)
output (0.9772805571556091, 0.08144091814756393)
This returns a float, which is the p-value for the hypothesis test.


Stats Vocab
Note **α** or the significance level is the probability of rejecting the null hypothesis when it is true. For example, a significance level of 0.05 indicates a 5% risk of concluding that a difference exists when there is no actual difference.

