After doing [Step 2](https://github.com/phyloviz/phyloDB/wiki/Folders), follow this **Step 3**.
Docker is a tool designed to make it easier to create, deploy, and run applications by using containers. Containers allow packaging up an application with all the parts it needs, such as libraries and other dependencies, and deploy it as one package. By doing so, the application will run on any other Linux machine containing docker, regardless of any customised settings that machine might have that could differ from the machine used for writing and testing the code. **You can follow the instructions or from 1, or from 2**.

## 1. Using docker desktop ##

1. Start docker engine. 

2.  **Build phylodb docker image**. We must create our docker application image, to run the respective application container. To do so, we need to navigate to the phylodb project folder, open terminal and run the command ```docker build -t phylodb .```. This command will search for a Dockerfile in the current directory, build the respective image and tag it as 'phylodb:latest'. **Note:** check if the Dockerfile in 'phylodb\Dockerfile' has a java version consistent with previous steps.

<img src=https://github.com/phyloviz/phyloDB/assets/1495120/c4abaafb-5765-46fa-b666-1ee6d8589580  width=400 height=300>

3. Check your docker engine resources. For this example, the resources can be:

<img src=https://github.com/phyloviz/phyloDB/assets/1495120/5f650fd2-8467-4626-981e-0e7af1c9b9f1  width=400 height=300>

4. **Run docker-compose file**. Now we run our containers with the database and application. To do so, we need to navigate to the first solution folder (```phyloDB-master```) and run the command  ```USER=$(id -u):$(id -g) DB_PATH=$HOME/instance1/db APP_PATH=$HOME/instance1/app docker-compose up -d```. 
This will start two containers, one with the phylodb application and the other with the Neo4j database. The ```USER=$(id -u):$(id -g)``` means that the container user will have the same permissions as the current user. The ```DB_PATH=$HOME/instance1/db``` and ```APP_PATH=$HOME/instance1/app``` are the directories that we created before and will now be used to bind mount. We also need to make sure that the database connection at application properties of phylodb project contains the name of the database service used in docker-compose file. At this moment we have our solution up and running. 

<img src=https://github.com/phyloviz/phyloDB/assets/1495120/954d7162-0412-4de8-acaf-76e9dac34a22 width=400 height=300>

You can also check that, for instance, the database is running on ```port 7474```. If using localhost, it can be ckecked in 
```http://localhost:7474/browser/```

4. **Initiate database**. After the database is started we need to load the schema with an admin user. These scripts are in the solution folder in '/scripts/init'. Now we need to run the command ```docker exec -it {CONTAINER ID} bash ```, where the 'CONTAINER ID' is the id of the database container, and start the Neo4j cypher shell by running ```cypher-shell -u neo4j -p password```. Once this is executed, we can now run the initiation scripts to the database.  In the previous image, 'CONTAINER ID' is phylodb-master_db_1.


## 2. Using docker command line ##

1. Start docker engine.

2.  **Build phylodb docker image**. We must create our docker application image, to run the respective application container. To do so, we need to navigate to the phylodb project folder, open terminal and run the command ```docker build -t phylodb .```. This command will search for a dockerfile in the current directory, build the respective image and tag it as 'phylodb:latest'


3. **Run docker-compose file**. Now we run our containers with the database and application. To do so, we need to navigate to the first solution folder (```phyloDB-master```) and run the command  ```USER=$(id -u):$(id -g) DB_PATH=$HOME/instance1/db APP_PATH=$HOME/instance1/app docker-compose up -d```. 
This will start two containers, one with the phylodb application and the other with the Neo4j database. The ```USER=$(id -u):$(id -g)``` means that the container user will have the same permissions as the current user. The ```DB_PATH=$HOME/instance1/db``` and ```APP_PATH=$HOME/instance1/app``` are the directories that we created before and will now be used to bind mount. We also need to make sure that the database connection at application properties of phylodb project contains the name of the database service used in docker-compose file. At this moment we have our solution up and running. 

You can also check that, for instance, the database is running on ```port 7474```. If using localhost, it can be ckecked in 
```http://localhost:7474/browser/```

4. **Initiate database**. After the database is started we need to load the schema with an admin user. These scripts are in the solution folder in '/scripts/init'. Now we need to run the command ```docker exec -it {CONTAINER ID} bash ```, where the 'CONTAINER ID' is the id of the database container, and start the Neo4j cypher shell by running ```cypher-shell -u neo4j -p password```. Once this is executed, we can now run the initiation scripts to the database.
In the previous image, 'CONTAINER ID' is ```phylodb-master_db_1```.

Next the last step, namely [Step 4](https://github.com/phyloviz/phyloDB/wiki/Initialization-scripts-in-the-database-container).


