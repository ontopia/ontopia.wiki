# Introduction

This wiki page describes how to go about making a new Ontopia release. It is kind of skeletal at the moment, but will be extended as time alllows.

  * Make sure your development copy is fully up to date and clean
  * Do a build and test it
  * Go through closed issues and mark them with ReleaseX.X.X.
  * Update whatsnew.xml with all closed issues and all new features
  * Grep the source code for @since %NEXT% tags and update those
  * Update the documentation date and version for changed files
  * Declare [[a feature freeze|FeatureFreezePolicy]]
  * Start a [release](https://github.com/ontopia/ontopia/actions/workflows/release.yml) workflow
    * Use the next logical version
  * Approve the [Maven Central release](https://central.sonatype.com/publishing/deployments)
  * Build and push the Docker image
    * Use the new tag as source
    * Make sure the first build the distribution (`mvn clean package -Pontopia-distribution-tomcat`)
  * Create a new Release on GitHub, based on the newly created release tag
    * Add the distribution zip to the release (can be downloaded from maven central, or from the docker build)
    * Create a changelog in the GitHub release if it is short
    * Link to the documentation 'what's new' page
    * Set the `latest` flag for the GitHub release if it is a full release
  * Publish the new documentation on ontopia.net (`/doc/X.Y.Z`)
  * Write a blog entry about the new release.
  * Add news item on project home page.
  * Post on Twitter about the release.
  * Notify the email list

The Maven Central Repository will update within an hour with the new release, the Maven search site can take up to a day.