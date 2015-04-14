# Introduction
This document describes what has changed in Ontopia between releases,
both at a higher level, and in more detail.

# Ontopia 5.3.0

This release is a bug fix and cleanup release and adds the new NameIF interface.

The following changes have been made:

  * Added NameIF interface to support operations that can return any name.
  * More generics were added to the Ontopia interfaces
  * The dependencies to patched artifacts hosted by the Ontopia repository (jing, trove and touchgraph) have been refactored to their respected pulic counterparts. This means the Ontopia repository is no longer present in the POM.
  * Removed the PoolableSetFactoryIF, PoolableSetIF and SetPoolIF interfaces and their implementing classes.
  * Improved the closing of TopicMapSourceIF objects when closing a TopicMapRepositoryIF object fixing possible memory leaks and clustering issues.
  * Added missing implementations for persisting reference title and base address changes in an RDBMS environment
  * Added functionality to LTM parser that allows reification based on a prefixed PSI
  * Added functionality to LTM parser that allows predefined PSI prefixes to be used when exporting a topic map
  * A long standing issue regarding difference of topic map loading in Navigator and Engine has been resolved. (issue 392 (on Google Code))
  * Added fallback-value functionality to tolog:id, tolog:oid and tolog:oid
  * Improved tag pool handling in navigator tags, also added tests for this.
  * Fixed the export of topic maps within Ontoploy (issue 466 (on Google Code))
  * Fixes missing classes in the Vizlet (issue 450 (on Google Code))
  * Upgraded to SLF4J 1.7.5
  * Fixed issues in the TMRAP-webapp that were blocking the Axis SOAP service. Note that the presence of Crimson on the classpath will still stop TMRAP from working as a SOAP service.

The following bugs have been fixed:

  * Issue 56 (on Google Code): Automate distribution uploading
  * Issue 66 (on Google Code): Remove dependency to patched 3rd-party libs
  * Issue 70 (on Google Code): Testing after installation failures
  * Issue 224 (on Google Code): Ontopia could show version number
  * Issue 232 (on Google Code): Execute RDBMS tests during build
  * Issue 392 (on Google Code): NavigatorApplication.getTopicMapRepository() returns different repository object then TopicMaps.getTopicMapRepository() for the same sources file
  * Issue 406 (on Google Code): Cant build ontopia from scratch
  * Issue 422 (on Google Code): ontopia/pom.xml contains duplicate maven-javadoc-plugin dependency
  * Issue 432 (on Google Code): Error in NextPreviousOptimizer
  * Issue 446 (on Google Code): Export in Ontopoly produces 0 byte file, Export in Ominigator produces correct result
  * Issue 450 (on Google Code): the failure when use "Visualize"
  * Issue 452 (on Google Code): LTM reification should support prefix:suffix notation
  * Issue 454 (on Google Code): LTMTopicMapWriter should support user defined prefixes
  * Issue 457 (on Google Code): Cannot create symmetric associations with the browse dialog
  * Issue 460 (on Google Code): Omnigator documentation specifies incorrect path for topicmaps location
  * Issue 465 (on Google Code): Upgrade slf4j to 1.6 or higher
  * Issue 466 (on Google Code): TMRAP webapp fails to start due to missing axis class
  * Issue 467 (on Google Code): tolog:out, :oid and :id tags should support fallback value
  * Issue 468 (on Google Code): RDBMSTopicMapSource should implement close() method
  * Issue 469 (on Google Code): TopicMapSourceIF could use close() method
  * Issue 470 (on Google Code): RDBMSTopicMapReference.setTitle is not persisted
  * Issue 471 (on Google Code): RDBMSTopicMapReference should implement methods to get and set base address
  * Issue 473 (on Google Code): RDBMSTopicMapSource.refresh might leave references open
  * Issue 474 (on Google Code): Documentation pages are missing tables of contents and section numbering
  * Issue 475 (on Google Code): RDBMS clustering throws exception when shared cache is off
  * Issue 476 (on Google Code): JGroups fails to include sub-dependency commons-logging
  * Issue 477 (on Google Code): SimpleClassifier holds files open
  * Issue 479 (on Google Code): Ability to build Ontopia without need for port 8080
  * Issue 480 (on Google Code): PoolableSet[Factory](Factory.md)[IF](IF.md) and SetPool[IF](IF.md) classes are unused and should be removed
  * Issue 481 (on Google Code): XTMTopicMapWriter does not add xlink namespace
  * Issue 482 (on Google Code): Ontopia distribution contains duplicate libraries
  * Issue 483 (on Google Code): Revision r2338 (on Google Code) exposes error in tolog SetTag when used with tag pooling

# Ontopia 5.2.2

This release is a bug fix release and introduces some new API methods for TopicIF.

The following changes have been made:

  * TopicIF now has the new optimized methods getOccurrencesByType(), getTopicNamesByType(), getAssociations() and getAssociationsByType(). The RDBMS implementation uses SQL queries for these methods to increase performance.
  * A long standing issue regarding merging of occurrence and name types in RDBMS topicmaps has been fixed (issue 409 (on Google Code))
  * Statistics of a topicmap can now be obtained from the new StatisticsIndexIF index
  * TMXMLWriter now supports setting prefixes beforehand

The following bugs have been fixed:

  * Issue 447 (on Google Code): The PostgreSQL specific searcher implementation is broken due to deprecated function use
  * Issue 448 (on Google Code): Topicmap statistics should be available though API
  * Issue 449 (on Google Code): TMXMLWriter should support user defined prefixes
  * Issue 411 (on Google Code): TopicIF should have a getOccurrencesByType(TopicIF type) method
  * Issue 409 (on Google Code): MergeUtils fails to merge names of name and occurrences types that do not have a subject identifier


# Ontopia 5.2.1
This release is a minor bug fix release, which includes the fixed vizigator and omnigator vizlet.

The following bugs have been fixed:
  * Issue 438 (on Google Code): Vizigator is not starting on Mac!
  * Issue 439 (on Google Code): TopicNameComparator might throw NullPointerException
  * Issue 440 (on Google Code): bat file pointing to noneixisting jar file in 5.2.0

For the full documentation see http://ontopia.net/doc/5.2.1

# Ontopia 5.2.0
This is the first release in the new Maven structure. It includes the modularization of Ontopia along with bug fixes along with some new functionality.

The following changes have been made:
  * Ontopia is now divided into Maven modules based functionality. For developers working with Ontopia as a dependency this means that there is a more controlled way of including parts of Ontopia as a dependency. This change does not affect Ontopia distribution users.
  * The distribution has been updated to include Tomcat version 6.
  * The DB2TM functionality has been extended and improved.
  * Ontopoly had several outstanding bugs. Support for exporting TM/XML and schema without data was added.
  * Tolog now supports negative integer values and some basic numeric operations through the numbers module.
  * Ontopia now uses Lucene 2.9.4 (up from 2.2.0).

The following bugs have been fixed:
  * Issue 41 (on Google Code): CVS tags in source code
  * Issue 59 (on Google Code): Modularize the product
  * Issue 60 (on Google Code): Tweak the directory-structure to add initial Maven2 support
  * Issue 152 (on Google Code): Document access control in Ontopoly
  * Issue 189 (on Google Code): Query text box in omnigator could be larger
  * Issue 285 (on Google Code): URIUtils.getURI to support resources
  * Issue 307 (on Google Code): Omnigator doesn't show correct "untyped" name for topics
  * Issue 325 (on Google Code): Ontopoly date and datetime fields don't allow user input
  * Issue 339 (on Google Code): export topicmap without data
  * Issue 344 (on Google Code): CanonicalXTMWriterTestGenerator is not included in test configuration + testdata baseline is outdated
  * Issue 363 (on Google Code): Document DB2TM changelog improvement
  * Issue 368 (on Google Code): Ontopoly 5.1.3 fails to add Subject identifier Identity for Topic classes
  * Issue 369 (on Google Code): Ontopoly - Removing fields from topic type definition
  * Issue 378 (on Google Code): Apache Tomcat should be updated to 5.5.33
  * Issue 380 (on Google Code): Class.forName uses wrong classloader
  * Issue 381 (on Google Code): StreamUtils.readString might return incorrect result
  * Issue 383 (on Google Code): Not all TMAPI2 test are ran in the trunk, and fail when enabled
  * Issue 384 (on Google Code): LTM export of RDBMS readonly topicmap causes ClassCastException
  * Issue 385 (on Google Code): tolog subject-locator predicate returns wrong costs iff topic is bound and IRI is unbound
  * Issue 386 (on Google Code): tolog reifies predicate returns wrong costs
  * Issue 387 (on Google Code): Docs "The Built-in tolog Predicates" - Wrong example for the reifies predicate
  * Issue 389 (on Google Code): coalesce() predicate in ontopia 5.1.3 doesn't allow unbound second argument
  * Issue 389 (on Google Code): coalesce() predicate in ontopia 5.1.3 doesn't allow unbound second argument
  * Issue 390 (on Google Code): Allow CTM topic map sources should be able to have their full-text indexes maintained just like XTM and LTM topic maps
  * Issue 391 (on Google Code): QueryUtils circumvents query processor caching for non-tolog languages
  * Issue 393 (on Google Code): JFlex is an unnecessary compile/runtime dependency
  * Issue 395 (on Google Code): Test-specific methods in FileUtils
  * Issue 397 (on Google Code): Documentation for Ontopia Web Editor framework is broken.
  * Issue 399 (on Google Code): Build date is wrong
  * Issue 407 (on Google Code): Ontopia distribution doesn't contain xerces.jar
  * Issue 408 (on Google Code): Cannot sort on numbers
  * Issue 412 (on Google Code): Ontopoly instances page takes very long to load on types with a lot of intsances
  * Issue 413 (on Google Code): The Tomcat download link returns a 404
  * Issue 415 (on Google Code): Build Ontopia from tomcat.zip, not tomcat.tar.gz
  * Issue 417 (on Google Code): Ontopoly access right 'NONE' gives a user read-write rights
  * Issue 418 (on Google Code): StringUtils.compare() should be case-sensitive
  * Issue 434 (on Google Code): NumbersModuleTest fails due to locale

For the full documentation see http://ontopia.net/doc/5.2.0
# Previous version
For release notes on previous version, see http://www.ontopia.net/doc/current/whatsnew.html