## Classic Setup

There are two ways to get the source of Hashtopolis: 

- Clone the full repository to the location on the web server where it should run, protect the directories which are outside of `src` and keep the git repository intact.
- Download the bundled version (https://archive.hashtopolis.org/server) which only contains the files which are required to run Hashtopolis (without CI and doc folder), extract it at the desired location.

NOTE: If you don't use one of these ways, updates will not be possible to applied directly. If you're hesitating to download the bundled version, you can bundle it yourself from the repository by navigating into the `ci/` directory and run `./bundle.sh`. With the created zip you then can proceed the same as with the bundle download.

Please check that you have the proper permissions set on files and folders within Hashtopolis' webroot.

After the above is complete navigate to your Hashtopolis URL with your favorite browser and you should automatically be forwarded to the installation procedure.

## Docker Setup

**IMPORTANT** Instructions not ready yet

With the release of version 0.14.0 the default installation method for Hashtopolis has been changed from using the bundled version to using Docker images. Currently, the Docker images are not hosted yet at the docker-hub, so you have to built them yourself.

Requirements:

* Instructions tested on Ubuntu 22.04
* Install docker, https://docs.docker.com/engine/install/ubuntu/
* Install docker compose v2 https://docs.docker.com/compose/install/linux/#install-using-the-repository

1. Clone the web-ui repo: `git clone https://github.com/hashtopolis/web-ui.git`
2. `cd web-ui`
3. Build the web-ui repo and tag it `docker build . -t hashtopolis-web-ui:latest`
4. Clone the server repo: `git clone https://github.com/hashtopolis/server.git`
5. `cd server`
6. Copy the env.example and edit the values to your likings `cp env.example .env`
6. Build the server docker image `docker compose build`
7. Start everything `docker compose up`
8. Access the new Hashtopolis UI through: http://127.0.0.1:8080 and the new Hashtopolis UI through http://127.0.0.1:4200
