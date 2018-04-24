These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

* Things you will need to setup Python Server: 
  * [Python 3.5 or later](https://www.python.org/)
  * [Flask](http://flask.pocoo.org/)
  * [scikit-learn](http://scikit-learn.org/stable/index.html)
  * [NumPy](http://www.numpy.org/)

  You can download [Anaconda](https://www.anaconda.com/download/) which comes bundled with everything.
  If flask is already not present in Anaconda, you can get it from [here](https://anaconda.org/anaconda/flask)
 
* Things you will need to setup Scala Client:
  * [IntelliJ for Scala](https://docs.scala-lang.org/getting-started-intellij-track/getting-started-with-scala-in-intellij.html)


### Running the Project
1. The first step is to clone the ScalaML Repository.

2. **Setting up the server**
  *  Open terminal and navigate to the project directory
  *  In the project folder the Server.py file contains the code for python server.
  *  From the terminal write the following commands to launch the server.
      ```
      export FLASK_APP=Server.py
      flask run
      ```
          
     ![](https://raw.githubusercontent.com/ArchitParnami/ScalaML/master/Images/flask.png)

     **Note**: If you are on Windows you need to use _set_ instead of _export_.

3. **Setting up the client**
  * Launch IntelliJ and make sure you have scala plugin installed.
  * From IntelliJ navigate to the project directory and open the “Client” Folder.
  * Once the project is opened you can run the code samples present in the /src/Examples directory from IntelliJ.


