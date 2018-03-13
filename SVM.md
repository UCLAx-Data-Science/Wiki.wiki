The idea:

What Logistic regression is draw a line between two classes.
SVM is like that line but with a margin. SVM tries to find the 'maximum marginal classifier'

The math is non-trivial : Convex optimization (Stanford has a course on this)
SVM fit takes a long time, but once it's done it's reasonably quick.

Neural network usually outperforms SVM.

The model has to store the support vectors, or the vector of values at the margin.

kernel = 'linear' logistic
          'poly'  circle
           'rbf' radio basis functions (use as default (the best) - local probability . local gaussian with a margin.)