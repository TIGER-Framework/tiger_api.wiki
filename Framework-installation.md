# Continuous Testing Service installation HowTo

## Required software setup

### Install Docker and Docker Compose
Install [Docker engine](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) to run the Framework containers and automated of the services deployment.

### Docker API setup
[Generate Docker API certificates](https://docs.docker.com/engine/security/protect-access/) for the secure remote control of the engine.
As an alternative to the official documentation the certificates can be generated using the [Docker container published by our team](https://github.com/TIGER-Framework-v2/tiger_certs_generator).

## Framework installation

### Docker Compose file
Create **docker-compose.yml** file with the following content and **change initial passwords** in it:
```
version: '3'
services:
  tiger_jmeter:
    image: tigerframework/tiger_jmeter:0.0.6.1

  influxdb:
    image: tiger_influxdb
    build: 
      context: tiger_influx
      dockerfile: Dockerfile
    hostname: influxdb.tiger-framework.com
    domainname: tiger-framework.com
    ports:
      - 8086:8086
    volumes:
      - ./influxdb:/var/lib/influxdb
    environment:
      - INFLUXDB_ADMIN_USER=tiger_admin
      - INFLUXDB_ADMIN_PASSWORD=psw
      - INFLUXDB_USER=tiger_user
      - INFLUXDB_USER_PASSWORD=tiger_psw
      - INFLUXDB_HTTP_AUTH_ENABLED=true

  db:
    image: postgres:9.6.18
    hostname:  db.tiger-framework.com
    domainname: tiger-framework.com
    environment:
      - POSTGRES_USER=tiger_rails
      - POSTGRES_DB=tiger_rails
      - POSTGRES_PASSWORD=test1
    ports:
      - "5432:5432"
    volumes:
      - ./tiger_postgres/db:/var/lib/postgresql/data
  api:
    build:
      context: tiger_api
      dockerfile: Dockerfile
    image: tiger_api
    hostname: api.tiger-framework.com
    domainname: tiger-framework.com
    entrypoint: ["./docker-entrypoint.sh"]
    environment:
      - RAILS_ENV=development
      - db_name=tiger_rails
      - db_username=tiger_rails
      - db_password=test1 
      - db_host=db
      - db_port=5432
    ports:
      - "3100:3100"
    depends_on:
      - tiger_jmeter
      - db
      - influxdb
```

### GitHub repositories setup and services composition
Create the **install.sh** script with the following content and execute it:
```
git clone https://github.com/TIGER-Framework/tiger_api.git
cd tiger_api
git checkout v0.1
git pull origin v0.1
cd ../
git clone https://github.com/TIGER-Framework-v2/tiger_influx.git
```

## Framework initial setup
1. Place the docker-compose and shell scripts in the same folder and execute the shell script;
2. Navigate to the http://127.0.0.1:3100/dockers to setup Docker host (required parameters to change: name, API key and certificate, IP/FQDN);
3. Navigate to the http://127.0.0.1:3100/influxdbs to setup InfluxDB adapter (required parameters to change: IP/FQDN);
4. Navigate to the http://127.0.0.1:3100/tests to create performance test configuration (no required parameters to change).

Now you're ready to schedule the test using the "Schedule test" column link.

