# Setup for development
## on Docker
#### Docker installation
[Install Docker Engine](https://docs.docker.com/engine/installation/)

#### Build image for tebukuro
```
$ bin/docker setup
```

#### Start containers
```
$ bin/docker start
```

#### Create database
```
$ bin/docker rake db:create
```

#### Migrate database
```
$ bin/docker db:migrate
```

#### Stop containers
```
$ bin/docker stop
```