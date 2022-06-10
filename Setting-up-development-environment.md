This guide will show you how to set up UGuide on your local machine for development purposes.

# Configuration
## Set up SSL
UGuide expects an SSL keypair to be present in a `ssl` directory at the root of the project. You can follow [this guide](https://medium.com/etc-a2z/setting-up-https-for-localhost-7e9a18253ca) on how to make an SSL keypair to use on your local machine. The resulting files should be placed at `ssl/server.crt` and `ssl/server.key`.

## Docker Compose
LearnLytics uses [Docker Compose](https://docs.docker.com/compose/) as it deployment system. This uses containerized services that run in a virtual environment ensuring that the system runs identically on varying development and production hardware. To run the service outside of a container follow the READMEs in the respective [backend](https://github.com/BenEdV/UGuide_backend) and [frontend](https://github.com/BenEdV/UGuide_frontend) repositories.

## Setting up environment
You will need to set up your own environment which you can use to configure UGuide. This can be done by copying the template
```
cp .env.template .env
```
In the environment you can set up your own environment

### Domain
A common issue when running UGuide locally is browsers not allowing cookies to work properly on localhost. You can usually fix this by changing the `DOMAIN_NAME` entry in `.env` to `127.0.0.1`, `localhost` or `dev.localhost`. Different browsers and REST API clients such as [Insomnia](https://insomnia.rest) will require different values for the domain so you will need to change this. A more permanent solution can be found by update your hosts file but this is only recommended for experienced users.

# Deployment
## Starting up Docker
The following command will create containers for each service in the stack with the necessary networks and volumes to connect the services and persist the databases.
```sh
docker-compose up -d
```
The services are taken down with the following command
```sh
docker-compose down
```

## Initialization Learning Locker
We use the [learning locker docker image](https://github.com/michzimny/learninglocker2-docker) created by [michzimny](https://github.com/michzimny). This is a docker image available at [dockerhub](https://hub.docker.com/r/michzimny/learninglocker2-app). Take the tag for the latest version and set `LL_TAG` in your `.env` file to this value. By the first set up you will need to initialize the learninglocker admin by running
```sh
docker-compose exec learninglocker_api node cli/dist/server createSiteAdmin [email] [organisation] [password]
```
The organization is not used by UGuide but you should remember the email and password used as you will use them to allow the backend to connect to learning locker in the next step.

## Initialize Backend Database, Create Admin User
You will need the initialize the backend database. This creates the Postgres tables and will add the default values such as activity types, permissions, roles, etc. which are defined in [learnlytics-backend/learnlytics/database/__init__.py](learnlytics-backend/learnlytics/database/__init__.py).
```sh
docker-compose exec backend ./create_metadb.py
```
Once running the `create_metadb.py` script you will be prompted to create an admin user.

## Browser access
The website is available at `https://localhost/login` on your develop machine (or `127.0.0.1` or `dev.localhost` depending on your `.env` configuration). In the `.env` configuration you can also setup a port for the unencrypted http access, this will redirect to the secure https URL.

### Log in
You can now log into the admin user you created by clicking on "Login with Thermos Account" and entering the credentials you created when initializing the backend database.

# Development
## Rebuild
If the codebase has changed `docker-compose up -d` will still run with the latest build of the codebase. To make a new build with the new codebase run
```sh
docker-compose build
```