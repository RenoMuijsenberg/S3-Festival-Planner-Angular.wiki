## Docker commands

### Create docker container(s) from docker-compose.yaml:
Docker-compose up

### Remove docker container(s) from docker-compose.yaml:
Docker-compose down

### Start docker container(s) from docker-compose.yaml:
Docker-compose start

### Stop docker container(s) from docker-compose.yaml:
Docker-compose stop

### Shell into running container:
docker exec -it 32396ee59772 bash



## MongoDB explained
Mongo stores documents (rows) in collections (tables). These documents are stored in BSON. The data in mongoDB is stored in key:value pair. A collection is like a table in SQL. 

## MongoDB essential commands
### Show all databases
show dbs;

### Use database
use databaseName;

### Create collection inside database
db.createCollection("collectionName");

### Drop collection inside database
db.CollectionName.drop();

### Insert into collection
db.CollectionName.insert();
db.CollectionName.insertMany();

### Showcollection inside database
show collections

### Remove database
db.dropDatabase();

### Database help
db.help();