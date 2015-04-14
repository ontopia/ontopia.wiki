## Ontopia's repositories
  * Releases: http://ontopia.googlecode.com/svn/maven-repository/
  * Snapshots: http://ontopia.googlecode.com/svn/maven-snapshot-repository/


## Examples

Here is a minimal POM that describes a dependency to Ontopia 5.0.1:
```
<project 
    xmlns="http://maven.apache.org/POM/4.0.0" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
        http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>example-app</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>
  <name>Cool app that uses Ontopia</name>
  <repositories>
    <repository>
      <id>ontopia</id>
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
</project>
```

POM that uses the 5.1.0 snapshot:
```
<project 
    xmlns="http://maven.apache.org/POM/4.0.0" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
        http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>example-app</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>
  <name>Cool app that uses Ontopia</name>
  <repositories>
    <repository>
      <id>ontopia</id>
      <url>http://ontopia.googlecode.com/svn/maven-snapshot-repository</url>
    </repository>
  </repositories>

  <dependencies>
    <dependency>
      <groupId>net.ontopia</groupId>
      <artifactId>ontopia-engine</artifactId>
      <version>5.1.0-SNAPSHOT</version>
    </dependency>
  </dependencies>
</project>
```