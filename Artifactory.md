# Introduction

In order to overcome the file size limitations of "maven hosts" that provide the library dependencies needed
to build many of the lab's software projects, the lab is now running an instance of JFrog's Artifactory on
`river`.  This is where some of the larger models and other resources have been placed.  This document
describes how

* the public can read from the repo and thereby reuse the models and other resources deposited there,
* certain authorized users can write to the repo and therefore publish to the wider world, and
* administers can install, configure, and integrate the system in case it should ever need to be reinstalled
 or just modified.

## For Model Readers

The URL for this repository is `http://artifactory.cs.arizona.edu`.  This location is little known to the wider
world, in particular, `sbt`, so in the `build.sbt` file of our typical project, a `resolver` needs to be added so
that the lab's servers are searched:

```scala
resolvers += "Artifactory" at "http://artifactory.cs.arizona.edu:8081/artifactory/sbt-release"
```
or
```scala
resolvers ++= Seq(
  // Other resolvers...
  "Artifactory" at "http://artifactory.cs.arizona.edu:8081/artifactory/sbt-release",
  // Other resolvers...
)
```

Next, make sure that `sbt` is looking for the right dependency.  That is determined by how the dependency
was named and versioned when it was uploaded to Artifactory.  Often the `README.md` file of the project
will explain how to specify the current version.  You will probably need to add lines similar to these:

```scala
libraryDependencies += "org.clulab" % "glove-42b-300d" % "0.1.0"
```
or
```scala
libraryDependencies ++= Seq(
  // Other library dependencies
  "org.clulab" % "glove-42b-300d" % "0.1.0",
  // Other library dependencies
)
```

Lastly, your program needs to be able to do something with the resource that should be contained
within the library dependency.  Resources are often placed in the `org.clulab` namespace, but
further details depend on the particular project.  Your code might look like some of these:

```scala
FileUtils.getTextFromResource("/org/clulab/glove/glove.840B.300d.txt")
```
```scala
val stream = classLoader.getResourceAsStream("/org/clulab/glove/glove.42B.300d.txt")
```
```scala
Factuality.loadFromResource("/org/clulab/facuality/models/FTrainFDevScim3.rnn")
```

## For Model Writers


## For Administrators

### Installation

### Configuration

### Integration
