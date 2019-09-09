# A. Before you do anything

Make sure you have a Sonatype account. If you don't, create one following the steps under **Once in your life** in this post: https://stackoverflow.com/questions/45963559/how-to-release-a-scala-library-to-maven-central-using-sbt 

# B. For each new developer machine

Make sure you have `gpg` and `sbt` installed and configured correctly. For this, follow the steps under **For every new developer machine** in this post: https://stackoverflow.com/questions/45963559/how-to-release-a-scala-library-to-maven-central-using-sbt 

# C. Publish

You can publish your models repository to Maven Central using either `sbt` or `mvn` as the build tools. See instructions below for each tool. 

## Using `sbt` as the build tool

1. Copy the directory structure from `/data/nlp/code/models-skeleton.tgz` on our servers.
2. Edit `build.sbt` to match your project's name. Change the name of the class in `src/main/scala/org/clulab/ProcessorsModelsDummyClass.scala` to something unique to your project.
3. Put the model file(s) into `src/main/resources/whatever/you/want`.
4. Run `sbt release`.

## Using `mvn` as the build tool

Steve said a while ago: We're working on uploading the `timenorm` and `geonorm` models as separate artifacts on Maven Central. That makes it easy to simply declare a standard dependency on these models. We should probably do the same thing for our other large resources (e.g., the glove vectors). Here's what I did:

1. Create a directory under `WorldModelers/resources/models` (https://drive.google.com/open?id=181EDjsXYlUhKAaxfVsKdEOWw4MmGvy3z).
2. Create a simple `pom.xml` file that declares the name of the project etc. See examples in the `timenorm` and `geonorm` directories.
3. Put the model file into `src/main/resources/whatever/you/want`.
4. Run `mvn clean package gpg:sign deploy` from the directory with the `pom.xml`.
5. Follow the standard instructions for closing and releasing to Maven Central (https://central.sonatype.org/pages/releasing-the-deployment.html).
