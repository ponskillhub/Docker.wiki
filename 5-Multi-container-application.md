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

```
docker run --name goals-frontend --rm -d -p 3000:3000 goals
```

### list available networks

```
docker network ls
```

### create goals network

```
docker network create goals-net
```

### create mongodb container

```
docker run --name mongodb --rm -d --network goals-net mongo
```

### create backend container

```
docker run --name goals-backend --rm -d --network goals-net goals-node
```

### create frontend container

```
docker run --name goals-backend --rm -d --network goals-net goals-node
```

### access environmental variable inside the container

```
process.env.MONGODB_USERNAME
```