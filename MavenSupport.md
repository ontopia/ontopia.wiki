## Ontopia's repositories
  * Releases: http://ontopia.googlecode.com/svn/maven-repository/
  * Snapshots: http://ontopia.googlecode.com/svn/maven-snapshot-repository/


## Examples

Here is a minimal POM that describes a dependency to Ontopia 5.0.1:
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
        <version>5.0.1</version>
    </dependency>
</dependencies>
```
