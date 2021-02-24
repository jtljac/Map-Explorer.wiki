To configure the mysql database settings in the project, you create a file called **mysql.properties** in the root of the project, or the same directory as the compiled jar/war file. This file can contain the following properties:

| Property Name | Default Value | Optional | Description |
|---------------|---------------|----------|-------------|
| address | localhost | yes | The address or IP of the database |
| port | 3306 | yes | The port of the database |
| schema | battlemap | yes | The database schema the program will use |
| dbUsername | N/A | no | The username used to access the database |
| dbPassword | N/A | no | The password used to access the database |

# Example file
```properties
dbUsername=testusername
dbPassword=testpassword
address=localhost
port=3306
schema=battlemap
```