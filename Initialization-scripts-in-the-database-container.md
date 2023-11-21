After doing [Step 3](https://github.com/phyloviz/phyloDB/wiki/phyloDB-docker-Image), follow this **Step 4**. In this Step we will initiate the database schema and update login access data. You can do it by **following or instructions from 1 or instructions from 2**.

##  1 Initialization scripts from browser ##

In this case, the database is hosted in localhost ```http://localhost:7474/browser/```, but as previously mentioned, it can be hosted in a given server. 

1. Insert the username ```neo4j``` and password ```password``` (also configurable when setting up the database).

<img src=https://github.com/phyloviz/phyloDB/assets/1495120/4206e38f-5205-4043-8f72-3adc538bc636 width=800 height=500>

2. In the ```neo4j``` console, insert login access data by running this script (https://github.com/phyloviz/phyloDB/blob/master/scripts/init/init_data.cypher).

<img src=https://github.com/phyloviz/phyloDB/assets/1495120/4dceb15a-434c-4476-a382-6eab5601b4c4 width=800 height=400>

We can then observe the result.

<img src=https://github.com/phyloviz/phyloDB/assets/1495120/a912fe48-a333-4507-b25b-38c60a1c5ec4 width=800 height=400>



<img src=https://github.com/phyloviz/phyloDB/assets/1495120/8e910a13-7f57-46e1-ab53-2df01c294aa0 width=800 height=400>

3. In the ```neo4j``` console, insert the database schema by running this script (https://github.com/phyloviz/phyloDB/blob/master/scripts/init/init_schema.cypher).

<img src=https://github.com/phyloviz/phyloDB/assets/1495120/d3f9d0f3-7f51-45a3-ae7b-9a6e3c7e6444 width=800 height=400>

We can then observe the result.

<img src=https://github.com/phyloviz/phyloDB/assets/1495120/6c7c2698-f984-4d7a-afff-e6bf2dda7270 width=800 height=400>



## 2. OR Initialization scripts from command line ##

   After the database is started we need to initiate it with an admin user and with the schema. These scripts are in the solution folder in '/scripts/init'. 

1. Run the command ```docker exec -it {CONTAINER ID} bash ```, where the 'CONTAINER ID' is the id of the database container. (we can consult the 'CONTAINER ID' running the command ```docker ps```.

2. Start the Neo4j cypher shell by running ```cypher-shell -u neo4j -p password```. 

3. In the ```neo4j``` console, insert the database schema by running this script (https://github.com/phyloviz/phyloDB/blob/master/scripts/init/init_schema.cypher) 

4. In the ```neo4j``` console, insert login access data by running this script (https://github.com/phyloviz/phyloDB/blob/master/scripts/init/init_data.cypher). The `provider` and `id` should be updated with actual email providers and accounts (e.g., `provider: 'google'` and `id: 'your.email@gmail.com'`).

There is a [video](https://www.youtube.com/watch?v=RWTc_ltefgU) which demonstrates how to deploy.