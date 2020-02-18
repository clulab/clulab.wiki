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
world, in particular, `sbt`, so in the `build.sbt` file of our typical project, a 

## For Model Writers


## For Administrators

### Installation

### Configuration

### Integration
