
* The Multinomial Logistic Regression, also known as SoftMax Regression due to the hypothesis function
* Multinomial Logistic Regression requires significantly more time to be trained comparing to Naive Bayes, because it uses an iterative algorithm to estimate the parameters of the model.
* Consider bag of words representation for the text and occurrence of a word is denoted by 1 and absence by 0.
* We are trying to estimate coefficient theta for every word and category combination.
* In addition, all vectors will include an additional “1” element for the intercept term.
* The probability score is calculated for all the classes i.e. 1/(1+e(-x))
* New document is classified based on highest probability 
* The cost function is calculated in the same way as we do for binary logistic regression 
* Theta parameters are calculated by gradient descent approach. 
* Logistic regression doesn’t just give us a decision boundary that separates the two classes – it gives us a probability density function
* LR gives the confidence score for predicting a particular class.

