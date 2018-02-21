**Variance Inflation Factor**<br/>

According to Wikipedia:<br/>
In statistics, the variance inflation factor (VIF) is the ratio of variance in a model with multiple terms, divided by the variance of a model with one term alone.[1] It quantifies the severity of multicollinearity in an ordinary least squares regression analysis. It provides an index that measures how much the variance (the square of the estimate's standard deviation) of an estimated regression coefficient is increased because of collinearity.<br/>

What the numbers mean:<br/>
if VIF equal or less than 1: no multicollinearity among factors<br/>
if VIF more than 1: factors may have some correlation<br/>
if VIF is more than 5: factors show high correlation<br/>
if VIF is larger than 10: factors shows high correlation that might be problematic, assume that the regression coefficients are poorly estimated due to multicollinearity. Remove highly correlated factors or use principal component analysis.<br/>

To do a multicollinearity check:<br/>
1. download the package called usdm<br/>
2. library(usdm)<br/>
3. vif(yourdataset)<br/>

To understand it better:<br/>
http://blog.minitab.com/blog/understanding-statistics/handling-multicollinearity-in-regression-analysis
