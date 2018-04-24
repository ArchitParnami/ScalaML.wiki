## ScalaML Available Classes

* **Model.scala:** Module which provides generic fit and predict methods which can be used by all the wrapper classes. The methods internally perform the conversion of the parameters, variables into json, execute the API’s, convert the output json into scala objects and return them.

* **Utility.scala:** Module which provides makePostRequest method responsible for executing the appropriate API’s

* **LinearRegression.scala:** Scala class which provides fit and predict methods and internally calls the python API’s to perform the Linear Regression using scikit-learn LinearRegression

* **LogisticRegression.scala:** Scala class which provides fit and predict methods and internally calls the python API’s to perform the Logistic Regression.

* **NaiveBayes.scala:** Scala class which provides fit and predict methods and internally calls the python API’s to perform classification using scikit-learn GaussianNB

## Example Code Files

* **LogExample.scala:** Program to demonstrate the use of scala logistic regression module.
* **LRExample.scala:** Program to demonstrate the use of scala linear regression module.
* **NBExample.scala:** Program to demonstrate the use of scala Naive Bayes classification module.
* **PriceRegression.scala:** Program to demonstrate the use of scala linear regression module on a sample  dataset.