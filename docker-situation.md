docker is used to containerize and orchestrate the edge up application, which consists of three main components: a  react frontend, a python fastAPI backend and a mongo database

## how docker is set up
### 1. docker files
`Dockerfile.frontend`
- builds the react frontend using a multistage build (nodejs for building and nginx for serving)
- copies the build static files to nginx and uses a custom `nginx.conf`
`Dockerfile.backend`
- sets up a python 3.10 environment
- installs system and python dependencies
- copies the backend code and exposes the port 8000 for the fastapi server
### 2. docker compose
`docker-compose.yml`
- user doe dev
- defines two services
	- `backend` python fastapu app, mounts `/uploads` as volume
	- `frontend` react app served by nginx
- both services are connected via a custom docker network
`docker-componse.prod.yml`
- used for production
- adds a `mongodb` service (with initialization script and persistant volume)
- the `backend` service connects to mongodb using credentials and env variables
- the `frontend` service is the same as in development, but also exposes port 443 for https


> [!NOTE] how mongo runs in production
> our `docker-compose.prod.yml` uses the official mongodb community edition docker image to run a self hosted mongodb instance as a container within your docker network
> - the service runs locally as a container `edgeup-mongodb`
> - data is persisted using a docker volumne `mongo_data`
> - the initialization is handled by a local script `mongo-init.js`
> - the backend connects to this local mongodb container using the internal docker network address (`mongodb`) and not an external atlas url anymore

### 3. volumes and networks
1. volumes
	- `/uploads` shared between host and backend container for file uploads
	- `mongodb_data`: persists mongodb data in prouction
2. networks
	- all services are attatched to a custom bridge network (`edgeup-network`) for internal communitcation

### 4. deployment script
`docker-deploy.sh`
- provides commands to build, start, stop and clean up containers for both development and production
- handles environment file setup and directory creation
- supports log viewing and cleanup


> [!NOTE] running the application in different environments
> to run the application in dev env (default) `./docker-deploy.sh dev`
> and to run the application in prod env `./docker-deploy.sh prod`


### 5. `.dockerignore`
excludes unnesssary fles (node_modules, python cache, logs, uploads, test files, etc) from docker build context to keep images small and build fast


### 6. config and health checks
- env variables are managed via .env files
- health checks are defined for backend service to ensure its running
- nginx serves the frontend and can be customised via `nginx.conf`

## summary
we have used docker to orchestrate the multi-container setup for both dev annd prod env's, ensuring isolated, reproducable envs for the frontend, backend and database