# Introduction

Download the Ontopia profile and code templates from the
[repository](http://code.google.com/p/ontopia/source/browse/sandbox/eclipse).

## Importing the Ontopia profile
  1. Select "Window" -> "Preferences" in Eclipse
  1. Select "Java" -> "Code Style" -> "Formatter" in the tree
  1. Click at "Import" and select the "ontopiaprofile.xml"
  1. Quit the "Preferences" dialog with a click at "OK"

## Ontopia and Eclipse

First add the svn to the subversion repositories ( I'm using subversive)
In the repository location use the 'check out as' entry in the context menu
and choose "check out as" a project configured using "New Project Wizard"
In the next dialog choose: "Java Project" add a name to the project
(e.g. ontopia) and press finish.

It will take a moment until the whole project is checked out. After
that you will get a lot of compiler errors.

Now you need to download the ivy dependencies. You can do this in a
terminal, using ant like described here:

http://code.google.com/p/ontopia/wiki/HowToBuild

after executing: `ant bootstrap` It should also be possible to run the
ant script in eclipse, but you need to add ivy to the ant path.

After the bootstrap refresh the ontopia project and now you have all
needed jars in the libs directory.

The last step is now to set the project properties right.
Open the properties dialog of the ontopia project and select "Java Build Path".

In the "source"-tab remove the src folder and press the "add folder"
button. Select in the new dialog "src/java".

To add the dependencies to the project select the libraries tab and
press add jars.
Add all jars in the lib folder. We also need the 3rdparty jars. Add
them all but the tmapi.jar.

When you close the properties dialog, your project should rebuild without any errors.


## Ontopoly and Eclipse

To create the Eclipse project do the following:

```
cd trunk/ontopia/src/webapps/ontopoly
mvn eclipse:eclipse
```

Import the "ontopoly" directory into your Eclipse instance and you'll have a working Eclipse project. The default project settings will give you a lot of compiler warnings. To disable these do the following:

  1. Right click on the project root folder. Select "Properties".
  1. Go to the "Java compiler" > "Errors/Warnings" page.
  1. Set "Serializable class without serialVersionUID" to "Ignore"
  1. Set "Unchecked generic type operation" to "Ignore"
  1. Set "Usage of a raw type" to "Ignore"
  1. Add ".svn" to "Java compiler" > "Building" > "Output folder" > "Filtered resources"

Ontopoly have been developed against Java 1.5, but we decided not to use many of the Java 1.5 features. This is what causes most of the compiler warnings.

We used to retrotranslate the Ontopoly WAR file to work with Java 1.4 as this used to be the supported Java version. Now that we've decided to support Java 1.5 we are more free to decide whether to use native 1.5 features or not.

...