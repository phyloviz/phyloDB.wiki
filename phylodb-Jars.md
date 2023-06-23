
1. The first step is to assure that you have [Java](https://www.java.com/en/) and [Maven](https://maven.apache.org/download.cgi) installed.
2. Download the source code of phyloDB. This will produce the file *phyloDB-master.zip*.
3. Extract the previous file.
2. Then, build the respective jar of this project. To do that it is needed to execute the command  ```mvn package -Dmaven.test.skip=true``` 
on the **phyloDB-master/algorithms** folder. 
3. The produce jar will be **phyloDB-master/algorithms/target** directory.