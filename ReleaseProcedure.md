# Introduction

This wiki page describes how to go about making a new Ontopia release. It is kind of skeletal at the moment, but will be extended as time alllows.

  * Make sure your development copy is fully up to date and clean
  * Do a build and test it
  * Go through closed issues and merged PR's and add them to a milestone x.x.x
  * Update whatsnew.xml with all closed issues, merged PR's and all new features
  * Grep the source code for @since %NEXT% tags and update those
  * Update the documentation date and version for changed files
  * Declare [[a feature freeze|FeatureFreezePolicy]]
  * Start a [release](https://github.com/ontopia/ontopia/actions/workflows/release.yml) workflow
    * Use the next logical version
    * This will create a [deployment to Maven Central](https://central.sonatype.com/publishing/deployments), which needs approval
    * An action pipeline is started for the new tag automatically which will:
      * Build and push the docker images: [verify they are present](https://hub.docker.com/r/ontopia/ontopia)
      * Create the Github release: [review it](https://github.com/ontopia/ontopia/releases) and set as latest when it is correct
      * Create a tar of the documentation for the new version: publish this on the website
  * Add news item on project home page.
  * Write a blog entry about the new release.
  * Post on Twitter about the release.
  * Notify the email list

The Maven Central Repository will update within an hour with the new release, the Maven search site can take up to a day.