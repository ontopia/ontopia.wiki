# Introduction

This document explains how to set up a minimal build environment so that you can build the Ontopia Maven source code, web applications, and complete distributions.

# Prerequisites

To be able to build the Ontopia source code you must have the following installed:

> - [Java 1.6](http://java.sun.com/javase/downloads/) or higher

> - [Apache Maven 2.2.1](http://maven.apache.org/) (maven 3 is not yet supported)

## Installing Java

  1. Download and install the distribution from [the Java site](http://java.sun.com/javase/downloads/).

## Installing Apache Maven

### MacOS
Java updates for Mac install and upgrade Maven for you automatically. Check the version that is installed by running the following command on a terminal:
```
mvn --version
```
You can skip installing Maven if your maven is already version 2.2.1

### Installation

  1. Download and unzip the distribution from [the Maven site](http://maven.apache.org/).
  1. Make sure your PATH environment variable contains the bin folder of your downloaded Maven

# Getting the source code

  1. Check out the source code from [Subversion](http://code.google.com/p/ontopia/source/checkout), instead of the `trunk`, use `branches/ontopia-maven`.
  1. Now you should have a directory called `ontopia` or `ontopia-read-only`. Go into this directory.
  1. Go to the `ontopia-maven` directory. Inside this directory you see a list of files that looks like this:

```
-rw-r--r--@ 1 qs  staff   1,0K 30 mrt 11:14 README.txt
drwxr-xr-x  6 qs  staff   204B  6 apr 16:54 ontopia-classify
drwxr-xr-x  6 qs  staff   204B  6 apr 16:52 ontopia-contentstore
drwxr-xr-x  7 qs  staff   238B  8 apr 09:20 ontopia-core
drwxr-xr-x  7 qs  staff   238B  6 apr 16:53 ontopia-db2tm
drwxr-xr-x  7 qs  staff   238B  6 apr 16:55 ontopia-distribution-tomcat
drwxr-xr-x  7 qs  staff   238B  6 apr 16:52 ontopia-navigator
drwxr-xr-x  6 qs  staff   204B  6 apr 16:54 ontopia-realm
drwxr-xr-x  7 qs  staff   238B  7 apr 00:23 ontopia-testrunner
drwxr-xr-x  6 qs  staff   204B  6 apr 16:53 ontopia-tmrap
drwxr-xr-x  6 qs  staff   204B  6 apr 16:54 ontopia-tmrap-aar
drwxr-xr-x  6 qs  staff   204B  6 apr 16:54 ontopia-vizigator
drwxr-xr-x  6 qs  staff   204B  6 apr 16:52 ontopia-webed
-rw-r--r--  1 qs  staff    16K  7 apr 00:23 pom.xml
drwxr-xr-x  5 qs  staff   170B 25 mrt 17:03 src
drwxr-xr-x  7 qs  staff   238B  6 apr 16:54 webapp-accessctl
drwxr-xr-x  7 qs  staff   238B  6 apr 16:54 webapp-i18n
drwxr-xr-x  7 qs  staff   238B  6 apr 16:54 webapp-manage
drwxr-xr-x  6 qs  staff   204B  6 apr 16:54 webapp-omnigator
drwxr-xr-x  8 qs  staff   272B  6 apr 16:55 webapp-ontopoly
drwxr-xr-x  6 qs  staff   204B  6 apr 16:54 webapp-root
drwxr-xr-x  6 qs  staff   204B  6 apr 16:55 webapp-tmrap
drwxr-xr-x  7 qs  staff   238B  6 apr 16:54 webapp-xmltools
```

# Running the build

  1. Run `mvn clean install` to start a build of Ontopia Maven. If this is the first time you are using Maven, or the first time you are building Ontopia Maven, it might take a long time to run the build because Maven will first download all needed dependencies.
  1. When the build is complete, the jar/war/aar files can be found it the `target` folders of the modules
  1. The jar/war/aar files will also be installed in your local maven repository, so they can be used as dependencies of your local projects.

Note that it is important to do at least one full `mvn clean install` before starting to change code.

## Using a different test port

Several modules use Jetty to run web based tests. Jetty will use port 8080 for this by default. To make Jetty use a different port (for example 9099) you can build Ontopia by running:

```
mvn clean install -Djetty.port=9099 -DargLine="-Dnet.ontopia.webed.test.testServerLocation=http://127.0.0.1:9099"
```

We are looking into changing the default testing port.

## Building on Windows
We are currently experiencing some issues with regards to building Ontopia on a Windows system. Several fixes have been committed to address these issues, yet one remains open for now. As a workaround, you can disable the maven-docbook-plugin in the omnigator and ontopoly pom's by commenting them out.

# Building the Ontopia distribution

  1. To build the Ontopia distribution containing a fully configured Tomcat 6 with all web-applications, run `mvn clean install -Pontopia-distribution-tomcat`
  1. You can find the distribution in the `target` folder of the `ontopia-distribution-tomcat` module
  1. Currently this is generated as a directory with the name `ontopia-distribution-tomcat-X.Y.Z-SNAPSHOT`

# Using a module as dependency

When one of the modules is used as a dependency for a maven project, all its dependencies will be resolved and included by Maven automatically. If you want to use one of the jars in a non-maven project, you'll have to include the dependency jars yourself. You can examine the pom.xml files for an overview of the dependencies of each module.

# Using the War files

The default build will generate standalone War files for the web-applications. This means they contain all the jars they need to operate in their `WEB-INF/lib` directory. When you want to share Topic Maps sources between applications, you should move these jars to the server's lib directory (or `common/lib` in tomcat 5).