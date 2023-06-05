[docker compose](https://docs.docker.com/compose/compose-file/)

all the services created inside the docker compose file will be added to a network. So its not required to specify a network.


### Docker compose

```
version: "3.8"

services:
  mondodb:
    image: "mongo"
    volumes:
      - data:/data/db
    env_file:
      - ./env/mongo.env
  # backend:
  # fronend:
volumes:
  data:
```

### remove all docker images

```
docker image prune -a
```

```
docker-compose up
```

### attached mode - default
```
- Network compose-01-starting-setup_default      Created                                                                      0.0s 
 - Volume "compose-01-starting-setup_data"        Created                                                                      0.0s
 - Container compose-01-starting-setup-mondodb-1  Created                                                                      2.0s 
Attaching to compose-01-starting-setup-mondodb-1
```

### detached mode

```
docker-compose up -d
```

### remove container and networks

```
docker compose down
```

### remove container, networks and volumes

```
docker-compose down -v
```


