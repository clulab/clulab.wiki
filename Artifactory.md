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

Each model in the Artifactory repository should be managed by one `sbt`-style project (or subproject) in a
GitHub repository.  One example is the [clulab/factuality](https://github.com/clulab/factuality) GitHub
repository, which contains a [factuality-models](https://github.com/clulab/factuality/tree/master/factuality-models)
`sbt`-subproject to manage a large model.  It is often a single file that is managed, so dedicating an entire
GitHub repository to the task can be excessive.  Therefore, some smaller library dependencies are handled within the [clulab/research](https://github.com/clulab/research) repository.  Two specific examples
are [glove-42b-300d](https://github.com/clulab/research/tree/master/glove-42b-300d) and [glove-840b-300d](https://github.com/clulab/research/tree/master/glove-840b-300d).  Consequently, the same [clulab/research](https://github.com/clulab/research) repository contains an additional [artifactory](https://github.com/clulab/research/tree/master/artifactory) project which serves as a template for additional
projects, whether they will be added to the research repository or be managed independently.

The [README.md](https://github.com/clulab/research/blob/master/artifactory/README.md) file in the [artifactory](https://github.com/clulab/research/tree/master/artifactory) sub-project of the [clulab/research](https://github.com/clulab/research) repository explains where model files should be placed in a project's
directory structure, which few files need to be edited to describe a new model, and then which commands
are necessary for getting the model released.  The code for "doing" the release is located in `build.sbt`.
After everything is prepared, the same command (`sbt release`) that is usually used to publish packages
to maven is used instead to publish them to the lab's server running Artifactory.  Some extra information
about the `release plugin` for `sbt` can be found on the [processor's wiki](https://github.com/clulab/processors/wiki/How-to-use-the-sbt-release-plugin).  Upon successful completion
of the release process, models should be available to readers as described above.

Model writers need to have an Artifactory account in order to upload their files, so when the model is ready
for release, have someone from the lab create an account for you.  You should be added to the `contributors`
group.  You need to [log in](http://artifactory.cs.arizona.edu:8081/artifactory/webapp), possibly to change your
password right away, but also to access the credentials that will be used in the release process instead of your
password.  Click on "Artifacts" in the dark grey area on the left side of the window.  Then in the upper right
corner you should see "Set Me Up", which you should also click.  Another window will open and in that you are
asked to "Type Password".  Do that and click on adjacent arrow.  Further down the page you should then see
text like
```
credentials += Credentials("Artifactory Realm", "river.cs.arizona.edu", "<USERNAME>", "<PASSWORD>")`
```
with your USERNAME filled in and a long token where the PASSWORD would otherwise be.  It is that token which
should be used in the `.credentials` file described in [build.sbt](https://github.com/clulab/research/blob/master/artifactory/build.sbt) of the sample
[artifactory](https://github.com/clulab/research/tree/master/artifactory) project.


## For Administrators

### Installation

Artifactory was installed on `river` based on [instructions](https://www.jfrog.com/confluence/display/JFROG/Installing+Artifactory) found at JFrog.  We're using the OSS
version from a Docker image.  The most important commands are these, which generally need to be run as `sudo`:

```sh
$ docker pull docker.bintray.io/jfrog/artifactory-oss
$ docker volume create --name artifactory_volume
$ docker run --name artifactory_container --restart on-failure -d -v artifactory_volume:/var/opt/jfrog/artifactory -p 8081:8081 artifactory_image
```

After these commands have been executed, the running instance of Artifactory should be accessible via web browser at [http://river:8081/artifactory/webapp](http://localhost:8081/artifactory/webapp), at least if you are local to the
server.  To arrange for access at [artifactory.cs.arizona.edu](http://artifactory.cs.arizona.edu:8081/artifactory/webapp),
see lab personnel and ask them to set up a reverse proxy.

### Configuration

Configuration was informed by advice from [https://inthecheesefactory.com/blog/how-to-setup-private-maven-repository/en](https://inthecheesefactory.com/blog/how-to-setup-private-maven-repository/en), which includes many screen shots and
instructions down to the click level.  Here are the basic steps that are applicable to us:

1. Access artifactory at [http://artifactory.cs.arizona.edu:8081/artifactory/webapp](http://artifactory.cs.arizona.edu:8081/artifactory/webapp).
1. Log in as the administrator using the default password.
1. Change the default password by going to Admin -> Users -> Change password, etc.
1. Create a group for contributors.
1. Set permissions for contributors.
1. Add users and distribute them into groups, including yourself as contributor.
1. In the general configuration settings set the file upload maximum size to 10GB or so.
1. Find the setting to allow anonymous access to repositories so that the public can download dependencies.
1. Create repositories.  We are using the `sbt` option.
1. Log off as administrator and log back on as yourself.
1. Generate an encrypted password which you will need too reference from your `build.sbt` file in order to
release to this repository.
1. Use the [artifactory project template](https://github.com/clulab/research/tree/master/artifactory) described
above to prepare your first model

### Integration

The lab provides, in addition to Artifactory, a running instance of Jenkins for continuous integration.
It executes unit tests for some projects, including [eidos](https://github.com/clulab/eidos),
[reach](https://github.com/clulab/reach), and [processors](https://github.com/clulab/processors).  Like Artifactory,
it also runs on `river` with a reverse proxy.  As a side effect, Jenkins has a difficult time connecting to Artifactory,
at least when Docker's default network bridge is used: our instance of Jenkins can't execute the unit tests with
library dependencies from our instance of Artifactory.  The [Bridge network tutorial](https://docs.docker.com/network/network-tutorial-standalone/) page describes quite well what to do in situations
like this.  The following commands (with additional assistance from `sudo`) have been used to remedy the situation:

```sh
# Rename the artifactory container that was created above.
$ docker container rename artifactory_container artifactory.cs.arizona.edu

# Create a new user-defined bridge named river-net.
$ docker network create --driver bridge river-net
# Connect the artifactory container to the new bridge.
$ docker network connect river-net artifactory.cs.arizona.edu
# Connect the jenkins container to the new bridge.
$ docker network connect river-net jenkins
# Check on the consequences.
$ docker network inspect river-net

# Disconnect artifactory from the old bridge.
$ docker network disconnect bridge artifactory.cs.arizona.edu
# Disconnect artifactory from the old bridge.
$ docker network disconnect bridge jenkins
# Check on the consequences.
$ docker network inspect bridge
```

