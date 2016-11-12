## Docker setup
* has been error
![no such image](https://github.com/shinosakarb/tebukuro/wiki/images/no_such_image_error.png)
* Stop containers
```
$ bin/docker stop
```
* Removes stopped service containers
```
$ docker-compose rm --all
```
* Remove all images
```
$ docker rmi $(docker images -q)
```
* Retry setup for Docker
  * [Setup for Docker](https://github.com/shinosakarb/tebukuro/wiki/Setup#on-docker)