# Docorize MongoDB
### Run the Mongo container

```
docker run --name mangodb --rm -d -p 27017:27017 mongo
```

### Remove all the stopped container

```
docker container prune
```

### Look at the logs of the mongodb container

```
docker logs mangodb
```

# Dockerize node app

### remove unused docker images

```
docker image prune -a
```

```
docker build -t goals-node .
```


