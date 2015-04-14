# Introduction

This wiki page describes how to go about making a new Ontopia release. It is kind of skeletal at the moment, but will be extended as time alllows.

  * Update whatsnew.xml with all closed issues and all new features. (Grep the source code for @since %NEXT% tags and update those.)
  * Update the documentation stylesheet's date and version
  * Go through closed issues and mark them with ReleaseX.X.X.
  * Declare [a feature freeze](http://code.google.com/p/ontopia/wiki/FeatureFreezePolicy)
  * Do a build and [test it](http://code.google.com/p/ontopia/wiki/HowToTestABuild)
  * Once a build has passed all tests you are ready to go, and may release either a beta or a full release.
  * For full releases, you need to [tag the repository](http://svnbook.red-bean.com/en/1.1/ch04s06.html). Example: `svn copy https://ontopia.googlecode.com/svn/trunk https://ontopia.googlecode.com/svn/tags/release-5.0.0 -m "Tagged release-5.0.0"`
  * Upload to Google Code, then remove/deprecate older releases.
  * Deploy the new version to the Maven2-repo. See below for details.
  * If any releases are removed you need to update the DownloadStats.
  * Add news item on project home page.
  * Update the published documentation on ontopia.net.
  * Write a blog entry about the new release.
  * Post on Twitter about the release.

# Updating the main Maven repository

Do as follows:

  * Create a new folder in maven-repository/net/ontopia/ontopia-engine/(version).
  * In the ontopia directory, run `ant ivy.make-pom`. Copy the resulting pom.xml into the repository directory.
  * Remove the junit, httpunit and tmapi-tests dependencies.
  * Add the following repositories to the pom.xml:
```
  <repositories>
    <repository>
      <id>net.ontopia</id>
      <url>http://ontopia.googlecode.com/svn/maven-repository</url>
    </repository>
    <repository>
      <id>org.tmapi</id>
      <url>http://www.tmapi.org/maven-repository/</url>
    </repository>
    <repository>
      <id>org.jboss</id>
      <url>http://repository.jboss.org/maven2</url>
    </repository>
  </repositories>
```
  * Copy ontopia.jar to the repository and rename accordingly.
  * Generate SHA1 checksums using `sha1sum <filename> | awk '{ print $1; }' > <filename>.sha1` for both the JAR file and the POM file.
  * Commit the changes.

# Updating the snapshot Maven repository

Do as follows:

  * Create a new folder maven-snapshot-repository/net/ontopia/ontopia-engine/(version)-(betaX)-SNAPSHOT.
  * Copy ontopia.jar into the folder, and name it ontopia-engine-(version)-(betaX)-SNAPSHOT.jar.
  * In the ontopia directory, run `ant ivy.make-pom`. Copy the resulting pom.xml into the repository directory.
  * Remove the junit, httpunit and tmapi-tests dependencies.
  * Add the following repositories to the pom.xml:
```
  <repositories>
    <repository>
      <id>net.ontopia</id>
      <url>http://ontopia.googlecode.com/svn/maven-repository</url>
    </repository>
    <repository>
      <id>org.tmapi</id>
      <url>http://www.tmapi.org/maven-repository/</url>
    </repository>
    <repository>
      <id>org.jboss</id>
      <url>http://repository.jboss.org/maven2</url>
    </repository>
  </repositories>
```
  * Generate SHA1 checksums using `sha1sum <filename> | awk '{ print $1; }' > <filename>.sha1` for both the JAR file and the POM file.
  * Add and commit.