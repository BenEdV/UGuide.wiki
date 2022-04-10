## Docker
[Docker](https://www.docker.com) is used to containerize the multiple component services of Learnlytics.

## Docker Compose
LearnLytics uses [Docker Compose](https://docs.docker.com/compose/) as it deployment system. Docker compose uses a `.yml` file to set up the containers. There are two found in the root of the `LearnLytics_deployment` repository, they can be used with
```
docker-compose -f develop.yml
docker-compose -f production.yml
```

### Up and Down
The containers can all be started with a single command. The `-d` flag will start the containers in daemon mode so that other commands can be performed. If the flag is left out the logs will be streamed to the shell.
```
docker-compose -f develop.yml up -d
docker-compose -f production.yml up -d
```
If the containers are running in the background the down command can be used. If the containers are not running in daemon mode the containers can be stopped with `ctrl+c`.
```
docker-compose -f develop.yml down
docker-compose -f production.yml down
```

### Build
With `up` the containers will automatically be built if they are no present containers. If the code has changed since the last time the containers were built the containers will have to be rebuilt before the changes propagate to the containers.
```
docker-compose -f develop.yml build
docker-compose -f production.yml build
```

### Logs
If the containers are running in the background you can view the logs with the following command. This is helpful for viewing error messages from the backend and databases.
```
docker-compose -f develop.yml logs
docker-compose -f production.yml logs
```

## Entering Containers
If you need to execute a `file.py` found in the backend you can use the following command.
```
docker exec -it learnlytics_backend_1 python file.py
```
The name of the container can deviate from `learnlytics_backend_1` use the `docker ps -a` to see the name of the containers.
To enter the shell of a container use a command such as
```
docker exec -it learnlytics_postgresdb_1 bash
```

## Postgres read database
To access the command line interface for the postgres database run the following command while on the server:
```
docker exec -it learnlytics_postgresdb_1 su postgres -c "psql -d backend_db -U Ben --password"
```
You will be prompted for a password this is the one found in `~/envfiles/postgresdb_production.env`, if the username or database name have changed you must adapt the call above with the new database name and username for `backend_db` and `Ben` respectively. Common commands used in the postgres CLI are 
* `\dt` list all tables in current database
* `\q` exit CLI
* `SELECT * FROM table_name;` to get all data in a table, don't forget the semicolon it is required.

For further info about the CLI refer to the [Postgres documentation](https://www.postgresql.org/docs/9.6/static/app-psql.html).