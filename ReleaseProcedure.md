# Introduction

This wiki page describes how to go about making a new Ontopia release. It is kind of skeletal at the moment, but will be extended as time alllows.

  * Make sure your development copy is fully up to date and clean
  * Do a build and test it
  * Go through closed issues and mark them with ReleaseX.X.X.
  * Update whatsnew.xml with all closed issues and all new features
  * Grep the source code for @since %NEXT% tags and update those
  * Update the documentation date and version for changed files
  * Declare [[a feature freeze|FeatureFreezePolicy]]
  * Execute `mvn release:prepare`
    * Set the desired version (full/beta)
    * Use the tag format `release-X.Y.Z`
  * Execute `mvn release:perform`
    * This will deploy the release to Maven Central via Sonatype OSS
    * This requires you have a public GPG key
  * Create the distribution package
    * Use the `target/checkout` folder created by the release steps
    * `mvn clean install -Pontopia-distribution-tomcat`
    * Zip the `ontopia-distribution-tomcat/target/ontopia-distribution-tomcat-X.Y.Z` folder as ontopia-X.Y.Z.zip
    * Build and push the docker image
  * Create a new Release on GitHub, based on the newly created release tag
    * Add the distribution zip to the release
    * Create a changelog in the GitHub release if it is short
    * Link to the documentation 'what's new' page
    * Set the `latest` flag for the GitHub release if it is a full release
  * Publish the new documentation on ontopia.net (`/doc/X.Y.Z`)
  * Write a blog entry about the new release.
  * Add news item on project home page.
  * Post on Twitter about the release.
  * Notify the email list

The Maven Central Repository will update within an hour with the new release, the Maven search site can take up to a day.