## Installation
This is an open source project built in Scala using SBT. There are a few ways of integrating or using this library:

* Using a CLI (command line tool) with a set of parameters to run the various processors.
* Embedding the JAR into your project and directly invoking the Processors.
* Or, by including the project as module on a Scala Multi Project.

### Requirements

* [Java 8 JDK or later](https://openjdk.java.net/)
* Install [SBT](https://www.scala-sbt.org/1.x/docs/Setup.html)
  * [Mac OS X](http://www.scala-sbt.org/release/docs/Getting-Started/Setup.html#mac)
  * [Windows](http://www.scala-sbt.org/release/docs/Getting-Started/Setup.html#installing-sbt)
  * [Linux - Ubuntu](https://www.scala-sbt.org/1.x/docs/Installing-sbt-on-Linux.html)
  * [Linux - Gentoo](http://www.scala-sbt.org/release/docs/Getting-Started/Setup.html#gentoo)
* (Optional) While not required, we do recommend using the [IntelliJ IDE](https://www.jetbrains.com/idea/download/)

### Scala Multi Project Setup
To include this project as a submodule within an SBT multi-project setup.
* Copy/clone the source code under your project's root directory. We recommend placing it under a *modules* folder on your root.
* Add the sub-project in your build.sbt file

```scala
scalaVersion in ThisBuild := "2.12.8"
lazy val soiltech = project in file ("modules/fsm-scala")
val proj = (project in file(".").dependsOn(soiltech)
```

### Quick Start

Clone the repository and install the dependencies. To run the unit tests, navigate into the submodule folder and run the unit tests with the SBT command:

```scala
cd modules/fsm-scala
sbt test
```

This will take a while as sbt will fetch the dependencies needed and compile the project. Once complete the ./sample/output folder will contain examples of surveyed and zoned test paddock image files. 

Note: If tests fail, re-run the sbt test command a few times as test input files may not have been fetched correctly. 

![Sample output 1](docs/images/testRes1.png) ![Sample output 2](docs/images/testRes2.png) ![Sample output 3](docs/images/testRes3.png) ![Sample output 4](docs/images/testRes4.png)

### Setting up an Intellj project with fsm-scala

#### Step 1: Add an Intellj Run Configuration
If there isn't already a run configuration for your project, create one. Open the run configurations dialog but clicking the button on the top right where it says 'Add Configuration'. On the dialog box, click the '+' icon on the top left and select 'sbt Task' on the drop down menu. 

#### Step 2: Configure the sbt Task
In the Tasks field, type 'run'. Untick 'Use sbt shell', then in Environment variables paste the following:
```
HADOOP_EMBEDDED=true
```
Hit ok, and press the play button on the top right next to your newly created run config to run your app.

![image](https://github.com/soiltechproject/fsm-docs/blob/master/tute-assets/intelliJ_run_settings.png)