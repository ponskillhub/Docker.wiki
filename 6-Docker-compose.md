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