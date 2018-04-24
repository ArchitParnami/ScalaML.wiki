_This example demonstrates Linear Regression using ScalaML._

* Please make sure your python server is running before executing this example.
* Open the _Client_ project folder from IntelliJ
* We are going to be running _Client/src/Examples/PriceRegression.scala_
* Data Folder: _/Client/data/LPvsBP/train.csv_

scalaml.LinearRegression's fit method accepts data in form of Array[Array[Double]] for input features and Array[Double] for output.

Therefore we read the data from the csv file and convert it into the required form.

    val src = io.Source.fromFile("./data/LPvsBP/train.csv")
    val X : ArrayList[Array[Double]] = new ArrayList[Array[Double]]()
    val Y : ArrayList[Double] = new ArrayList[Double]()

    for(line <- src.getLines().drop(1)) {

      val Array(x, y) = line.split(",").map(_.trim)
      X.add(Array(x.toDouble))
      Y.add(y.toDouble)
    }

    val XA : Array[Array[Double]] = new Array[Array[Double]](X.size())
    val YA : Array[Double] = new Array[Double](X.size())
    for (i <- 0 until X.size) {
      XA(i) = X.get(i)
      YA(i) = Y.get(i)
    }

    val XTest:Array[Array[Double]] = (10 to 25).toArray.map(x=> Array(x.toDouble))

**Training and Making Prediction**

    val reg = new LinearRegression()
    reg.fit(XA, YA)
    val predictions = reg.predict(XTest)

**Writing the results to File**

    val pw = new PrintWriter(new File("./data/LPvsBP/results.csv" ))
    for(i <- 0 until XTest.size) {
      var s = XTest(i)(0).toString
      s = s + "," + predictions(i).toString
      pw.println(s)
    }
    pw.close

* Visualizing the results.csv using Matplotlib
* Launch Spyder from anaconda and then open and execute _/Client/data/LPvsBP/script.py_

![](https://raw.githubusercontent.com/ArchitParnami/ScalaML/master/project/Client/data/LPVsBP/plot.png)


