# Introduction

Ontopia contains an implementation of [TMAPI 2.0](http://www.tmapi.org/2.0/) and this page contains some minimal documentation about how to use it. We should migrate this into the documentation proper at some point, but haven't yet done so.

# How to access the implementation

All you need to do is put tmapi.jar and ontopia.jar on the classpath, then do something like the following:

```
TopicMapSystemFactory factory = TopicMapSystemFactory.newInstance();
TopicMapSystem sys = factory.newTopicMapSystem();
Locator tmid = sys.createLocator("http://example.org/mytm");
TopicMap tm = sys.createTopicMap(locator);
```

Now you have a TMAPI topic map and can start working with it.

# Converting objects

In some cases one starts with an Ontopia topic map and wants to wrap it using TMAPI. Here is how this might be done:

```
// read Ontopia topic map from some file
TopicMapIF tm = ImportExportUtils.getReader(filename).read();

// do TMAPI setup
TopicMapSystemFactory factory = TopicMapSystemFactory.newInstance();
TopicMapSystem sys = factory.newTopicMapSystem();

// create TMAPI topic map object
TopicMap topicmap = ((MemoryTopicMapSystemImpl) sys).createTopicMap(tm); 
```

That's all.