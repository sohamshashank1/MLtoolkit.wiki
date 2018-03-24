* The regularization term is what people usually forget to add. The regularization term controls the complexity of the model, which helps us to avoid overfitting.
Nice explanation is available at: http://xgboost.readthedocs.io/en/latest/model.html

* L1 regularization penalizes the sum of the absolute values of the weights. L2 regularization penalizes the sum of the squared values of the weights.
* L1 regularization sometimes has a nice side effect of pruning out unneeded features (feature selection) by setting their associated weights to 0.0 

* L2 doesn't do feature selection.

* L2 regularization limits model weight values, but usually doesn’t prune any weights entirely by setting them to 0.0.
* A downside of using L1 regularization is that the technique can’t be easily used with  those algorithms that use calculus to compute gradient. 
* L2 regularization can be used with any type of training algorithm.

* The major advantage of using regularization is that it often leads to a more accurate model. The major disadvantage is that it introduces an additional parameter value that must be determined, the regularization weight. 
* L2 is computationally efficient than L1