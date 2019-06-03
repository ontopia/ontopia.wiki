<img src="https://www.ontopia.net/images/logoBig.gif"/>

Welcome to Ontopia, the open source tools for building, maintaining and deploying 
[Topic Maps](http://en.wikipedia.org/wiki/Topic_Maps)-based applications. This wiki contains resources for developers 
working on, or with, Ontopia. 

If you are a starting user of Ontopia, or want more general information, we recommend you check out 
[the Ontopia.net website](http://ontopia.net).

## Get Ontopia
[<img src="https://www.ontopia.net/images/download-button.png"/>](../releases/latest)

### Older versions
 * [Ontopia 5.2.2](../releases/tag/ontopia-5.2.2)

> **Note**: Using older versions is not advised

---

## Using Ontopia
You can use the above link to download a full Ontopia package that includes a fully configured 
[Tomcat](http://tomcat.apache.org/) instance that you can run on your local machine. This will allow you to start 
working with Topic Maps. See the [requirements](./InstallGuide#Requirements) and [[installation guide|InstallGuide]].

### Maven
You can also use Ontopia as a [maven](https://maven.apache.org/) dependency, allowing you to build Topic Maps 
applications yourself:
```xml
<repositories>
    <repository>
        <id>ontopia-releases</id>
        <url>http://ontopia.googlecode.com/svn/maven-repository</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>net.ontopia</groupId>
        <artifactId>ontopia-engine</artifactId>
        <version>5.3.0</version>
    </dependency>
</dependencies>
````
See the [[Modules]] page for more possible maven modules and their function.

---

## Need more help?
* We have a [home page](http://www.ontopia.net).
* We have a [blog](http://ontopia.wordpress.com/).
* A [mailing list](http://groups.google.com/group/ontopia) has been set up.
* Join us for a chat on IRC: irc.freenode.net#ontopia ([log](http://logs.subjektzentrisch.de/ontopia/)).
* We are on [Twitter](http://twitter.com/ontopia).
