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
* Copy/clone the source code under your project's root directory. We recommend placing it under a **modules* folder on your root.
* Add the sub-project in your build.sbt file

```scala
scalaVersion in ThisBuild := "2.12.8"
lazy val soiltech = project in file ("modules/fsm-scala")
val proj = (project in file(".").dependsOn(soiltech)
```