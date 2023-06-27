After doing [Step 1](https://github.com/phyloviz/phyloDB/wiki/phylodb-and-Algorithms-Jars), follows this **Step 2**.
The solution will hold data such as, database data, logs, plugins and configuration, as well as the application logs. To maintain this data we must create the respective folders, that will be [bind mounted](https://docs.docker.com/storage/bind-mounts/) by docker later. We also need to  use the Neo4j apoc library, provides access to user-defined procedures and functions which extend the use of the [Cypher query language](https://neo4j.com/docs/cypher-manual/current/introduction/) into areas such as data integration, graph algorithms, and data conversion. Thus, we must follow these steps

1. Download the [Neo4j apoc core](https://github.com/neo4j/apoc/releases) jar

1. Download the [Neo4j apoc extended](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases) jar. 


2. Create the following folders with this structure, if is a subdirectory of directory home (that depends on the operating system):
   ```
   \$HOME\instance1
      \db
         \data
         \logs
         \plugins
      \app
         \logs
   ```
Example, where instance1 directory is named as MYphylo:

<img src=https://github.com/phyloviz/phyloDB/assets/1495120/b85174da-0782-4378-ac3b-5d657bc51440, width=800, height=200>

 
3. **Copy algorithms and apoc jars to bind mount plugin folder**. Then we will have our folder structure as the following:
   ```
   \$HOME\instance1
      \db
         \data
         \logs
         \plugins
            algorithms-1.0.jar
            apoc-5.9.0-core.jar
            apoc-5.9.0-extended.jar
      \app
         \logs
   ```
You can then continue to [Step 3](https://github.com/phyloviz/phyloDB/wiki/phyloDB-docker-Image)