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

### DockerFile

```
FROM node

WORKDIR /app

COPY package.json .

RUN npm install

COPY . .

EXPOSE 80
```

```
docker build -t goals-node .
```



# Dockerize node app

### remove unused docker images

```
docker image prune -a
```

```
docker build -t goals-node .
```

# Dockerize the front end application

```
FROM node

WORKDIR /app

COPY package.json .

RUN npm install

COPY . .

CMD [ "npm", "start" ]
```


