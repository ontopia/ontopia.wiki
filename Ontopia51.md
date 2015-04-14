# Introduction

This page explains the process towards the Ontopia 5.1 release so that we can all pull together in the same direction to get it out.

# Major changes

These are the major changes we are introducing for certain in Ontopia 5.1:

  * tolog updates
  * CTM import (in line with final spec; LMG)
  * XTM 2.1 import/export (lheuer)
  * JTM import/export (?)
  * documentation and public API to classification module (LMG)
  * generics in core API (qsiebers)
  * TopicNameIF.getType() never returns null any more (issue 162; thomas neidhart + LMG)

This list probably isn't complete, so please feel free to suggest more items.

## Minor changes

We've also added:
  * new Omnigator query plugin
  * Ontopoly can now be embedded using jQuery. See examples/embedded-jquery.jsp
  * Ontopoly now works with WebLogic because we've fixed serialization issues
  * Ontopoly upgraded to use Apache Wicket 1.4.8

# Further changes in the pipeline

A feature freeze (FeatureFreezePolicy) is now in effect, so any further changes will have to wait for a later release.

# Tasks

We must complete the list of [all the 5.1 issues](http://code.google.com/p/ontopia/issues/list?q=label:Release5.1.0), then close them.

After that, we can follow the ReleaseProcedure and release.
