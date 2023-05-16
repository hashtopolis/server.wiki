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

## Upgrading non-docker setup
(Not supported)

1. Download newest release
1. `curl -sS https://getcomposer.org/installer | php`
2. `sudo mv composer.phar /usr/local/bin/composer`
3. `sudo composer install --working-dir=/var/www/hashtopolis`
4. Add the following snippet to your apache2 conf:
```
<Directory "/var/www/hashtopolis/src/api/v2">
    AllowOverride All
</Directory>
```
5. `service apache2 restart`

## Upgrading non-docker to docker

There are multiple ways to migrate the data from your non-docker setup to docker. You can of course completely start fresh; but if you want to migrate your data there are multiple ways to do this.

### New database

You can reuse your old database server or also migrate the database to a docker container.

1. Install docker to your system (https://docs.docker.com/engine/install/ubuntu/)
2. Create a database backup `mysqldump <database-name> > hashtopolis-backup.sql`
3. Make copies of the following folders, can be found in the hashtopolis folder along side the index.php:
  * files
  * import
  * log
4. Git clone server repo into a new folder
4. Edit the docker-compose file:

```
version: '3.7'
services:
  hashtopolis-server:
    container_name: hashtopolis-server
    build:
      context: .
      target: hashtopolis-server-prod
    restart: always
    volumes:
      - <path to where you want to store your hashtopolis files>:/usr/local/share/hashtopolis:Z
    environment:
      HASHTOPOLIS_DB_USER: $MYSQL_USER
      HASHTOPOLIS_DB_PASS: $MYSQL_PASSWORD
      HASHTOPOLIS_DB_HOST: $HASHTOPOLIS_DB_HOST
      HASHTOPOLIS_DB_DATABASE: $MYSQL_DATABASE
      HASHTOPOLIS_ADMIN_USER: $HASHTOPOLIS_ADMIN_USER
      HASHTOPOLIS_ADMIN_PASSWORD: $HASHTOPOLIS_ADMIN_PASSWORD
    depends_on:
      - db
    ports:
      - 8080:80
  db:
    container_name: db
    image: mysql:5.7
    restart: always
    volumes:
      - db:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: $MYSQL_ROOT_PASS
      MYSQL_DATABASE: $MYSQL_DATABASE
      MYSQL_USER: $MYSQL_USER
      MYSQL_PASSWORD: $MYSQL_PASSWORD
  hashtopolis-web-ui:
    container_name: hashtopolis-web-ui
    image: hashtopolis-web-ui:latest
    restart: always
    depends_on:
      - hashtopolis-server
    ports:
      - 4200:4200
volumes:
  db:
```

Copy env.example to `.env` in the root of the cloned folder:

```
MYSQL_ROOT_PASS=<password for the root user of the database container
MYSQL_DATABASE=<database name to be used in hashtopolis>
MYSQL_USER=<database user used for hashtopolis)
MYSQL_PASSWORD=<password user for the database user>

HASHTOPOLIS_ADMIN_USER=admin
HASHTOPOLIS_ADMIN_PASSWORD=hashtopolis
HASHTOPOLIS_DB_HOST=db
```

The HASHTOPOLIS_ADMIN_USER is only used during setup time and once you import the database backup will be replaced with your old data.

1. Next, build the docker images. `docker compose build`
  - NOTE: currently the web-ui is not available yet. You have to build and tag that manually: `docker build . -t hashtopolis-web-up:latest`
2. Copy the files, import, and log to the new location you refered to in the docker-compose file.
3. In the same folder create a `config` folder: `mkdir config`
2. Start the docker container `docker compose up`
3. To migrate the data, first copy the database backup towards the server: `docker cp hashtopolis-backup.sql hashtopolis-server:/var/www/html`
4. Login on the container: `docker exec -it hashtopolis-server /bin/bash`
5. Import the data: `mysql -u root -d db -Dhashtopolis -p < hashtopolis-backup.sql`
  - If you get errors like `Unknown collation: ‘utf8mb4_0900_ai_ci’` run the following two commands: `sed -i 's/utf8mb4_0900_ai_ci/utf8_general_ci/g' hashtopolis-server.sql` && `sed -i 's/CHARSET=utf8mb4/CHARSET=utf8/g' hashtopolis-backup.sql`
6. Exit the container
7. Copy the content of the PEPPER from the `inc/conf.php file and place them into `config/config.json`

Example conf.php:
```
...
$PEPPER = [..., ..., ..., ...];
...
```

Becomes `config/config.json`:
```
{
  "PEPPER": [..., ..., ..., ...],
}
```

### Re-use database

1. Repeat all the steps above, but you don't need to export/import the database. Only make sure that you point the settings inside the `.env` file to your database server and that the database server is reachable from your container.