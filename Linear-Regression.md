Linear Regression:

F = \beta 0 + \beta1 X1 + ....

Reason why linear regression can't be converted to classification
Because the fitting function is internally calculus/derivative which won't return a splitting value that is continuous.

Hence , logistic regression which is a sigmoid.
y = 1 / (1+ e^-x)

If x is 0, then y is 1/2.
If x is really high, then y is 0
If x is small, then y is 1

e^1000000000 = infinity
e^-1000000000 = 0

Logistic regression equn:

g = 1/ (1+e^-(\beta0 + \beta1 X1 + ....)

If you had 4 classes you would have 4 such equations

The probabilities of the classes will add to 1.