Welcome to the ScalaML wiki!

## How does ScalaML work?
In simple words, you create a wrapper class in Scala for your scikit-learn class in python. A Python Server which runs locally, receives requests from your Scala class to do machine learning. Machine learning is done using scikit-learn and results are sent back to your Scala class.

The design of your Scala class is kept same as scikit-learn class so can do machine learning in Scala just as you did in Python.

## Architecture
![](https://raw.githubusercontent.com/ArchitParnami/ScalaML/master/Images/Architecture.png)


 ## So how does it look like?
![](https://raw.githubusercontent.com/ArchitParnami/ScalaML/master/Images/Comparison.png)
