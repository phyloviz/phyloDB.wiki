Database: schema initiation and login access data

1 **Initialization scripts from browser** ex: ```http://localhost:7474/browser/```

or

1. **Initialization scripts from command line**

   After the database is started we need to initiate it with an admin user and with the schema. These scripts are in the solution folder in '/scripts/init'. Now we need to run the command ```docker exec -it {CONTAINER ID} bash ```, where the 'CONTAINER ID' is the id of the database container, and start the Neo4j cypher shell by running ```cypher-shell -u neo4j -p password```. Once this is executed, we can now run the initiation scripts to the database.



There is a [video](https://www.youtube.com/watch?v=RWTc_ltefgU) which demonstrates how to deploy.