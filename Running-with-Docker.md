
We have tested Docker on Ubuntu 18.04 server.

S-TIP Docker image includes RS, GV, and SNS.

## Install Docker-compose

[Install Docker-compose](https://docs.docker.com/compose/install/).

## Run docker-compose

docker-compose pull a `seamlesstip/stip:latest` image on DockerHub. (see docker-compose.yml for details).

```
$ git clone https://github.com/s-tip/stip-common.git
$ cd stip-common/docker
$ docker-compose up
```
If you are using macOS/Windows, There is a problem that docker volumes don't work with MongoDB. Comment out "volumes" line in docker-compose.yml.

## Access to the Web GUI

At first, you **must** access RS with the following URL and change the default password.

* RS

https://[yourIPaddress]:10001

```
username: admin 
password: admin
```

Then you will be able to access GV/SNS with the following URL.

* GV

https://[yourIPaddress]:10000

* SNS

https://[yourIPaddress]

If you see the "Internal Server Error" page, please restart the docker-compose command.

## Tutorial

See the [Tutorial](https://github.com/s-tip/stip-common/wikis/Tutorial).