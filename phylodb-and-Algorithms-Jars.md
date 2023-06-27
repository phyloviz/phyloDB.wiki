
For this step, you first assure that you have [Java](https://www.java.com/en/), [Maven](https://maven.apache.org/download.cgi) and [Gradle](https://gradle.org/install/) installed. Notice that Java and Gradle must be [compatible](https://docs.gradle.org/current/userguide/compatibility.html). Then, you can **follow the instructions 1, 2 o simply 3 use the jars previously generated for testing in localhost.**.

## 1. Using an IDE - IntelliJ ##

## 2. OR using command line ##
2. Download the source code of phyloDB. This will produce the file *phyloDB-master.zip*.
3. Extract the previous file. Then you may do the following steps or in the command line or in and IDE such as IntelliJ.
2. Then, build the respective jars: 
    1. _Jar for the algorithms project_. To do that it is needed to execute the command  ```mvn package -Dmaven.test.skip=true``` 
on the **phyloDB-master/algorithms** project folder. 
The produced jar will be **phyloDB-master/algorithms/target** directory. The algorithms project contains the user defined procedures that shall be used by the Neo4j database. With this step, the provided algorithms are packaged
in a jar file. 
    2. _Jar for the phyloDB project_. **Make sure that your gradle and java are compatible**. To build the respective jar of this project, it is needed to execute the command ```gradlew bootJar``` on the **phyloDB-master/phylodb** project folder. Note, in mac the command is ```.\gradlew bootJar```. This will produce a jar at **phyloDB/build/libs** directory. The phylodb project contains the api. **Note:**. for this example to work, the key ```spring.data.neo4j.uri```, in ```application.properties``` file , must have the value ```bolt://database_host:7687```, where database_host must be replaceable for the host of the database.

## OR 3. Using the jars previous generated for testing in localhost ##
Alternatively, you can use these jars (...), build with Java ... and Grade ..., where the database host is localhost. 