# Introduction

This is not a full introduction, but a placeholder were we have captured bits and pieces of useful information. Assistance in extending this is most welcome.

# How to inject a TopicMapStoreIF

This example defines an RDBMSTopicMapStore configured with a MySQL database. The DDL for schema creation can be found in the distribution.

```
<bean name="topicMapStore" 
  class="net.ontopia.topicmaps.impl.rdbms.RDBMSTopicMapStore">
  <constructor-arg>
    <map>
      <entry key="net.ontopia.topicmaps.impl.rdbms.DriverClass"
        value="com.mysql.jdbc.Driver" />
      <entry key="net.ontopia.topicmaps.impl.rdbms.ConnectionString" 
        value="jdbc:mysql://localhost/ontopiasample" />
      <entry key="net.ontopia.topicmaps.impl.rdbms.Database" value="mysql" />
      <entry key="net.ontopia.topicmaps.impl.rdbms.UserName" value="ontopia" />
      <entry key="net.ontopia.topicmaps.impl.rdbms.Password" value="ontopia" />
      <entry key="net.ontopia.topicmaps.impl.rdbms.ConnectionPool" value="false" />
    </map>
  </constructor-arg>
</bean>
```