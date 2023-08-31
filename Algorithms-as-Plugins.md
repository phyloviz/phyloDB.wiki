In phyloDB, algorithms (user-defined procedures) are supported as Neo4j plugins, using the APOC library.
A user-defined procedure is a mechanism that extends Neo4j through the writing of custom code which can be also invoked directly from Cypher. 
These procedures can take arguments, perform operations on the database and return results. 

Plugins, intended to extend Neo4j to support inference and vizualization algorithms will be available as **procedures**.

To implement an algorithm as a plugin, it must be taken the following steps:

### 1. Create a new Procedure
Different procedures can be added by creating a sub-type of the ``Procedure`` type

```
public abstract class Procedure {
  @Context
  public GraphDatabaseService database;
  @Context
  public Log log;
} 
```
  
### 2. 



Once implemented as described before, the algorithm can be compiled and packaged in a jar file, and deployed in the Neo4j **plugins** directory.
 
