
We have tested Docker on Ubuntu 18.04 server.

S-TIP Docker image includes RS, GV and SNS.

## Install Docker-compose

[Install Docker-compose](https://docs.docker.com/compose/install/).

## Pull S-TIP Docker Image

```
$ docker pull ykoji8681/stip
```

## Run docker-compose

```
$ git clone https://github.com/s-tip/stip-common.git
$ cd stip-common/docker
$ docker-compose up
```
If you are using MacOS/Windows, There is a problem that docker volumes doesn't work with MongoDB. Comment out "volumes" line in docker-compose.yml.

## Access to the Web GUI

At first, you **must** access to RS with following URL and change the default password.

* RS

https://[yourIPaddress]:10001

```
username: admin 
password: admin
```

Then you will be able to access GV/SNS with following URL.

* GV

https://[yourIPaddress]:10000

* SNS

https://[yourIPaddress]

If you see "Internal Server Error" page, please restart docker-compose.

## Tutorial

See the [Tutorial](https://github.com/s-tip/stip-common/wikis/Tutorial).