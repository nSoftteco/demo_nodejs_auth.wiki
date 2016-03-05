### For installation instructions, please use the following links:

* [Docker+MongoDB][docker-mongodb]
* [Docker+NodeJS][docker-nodejs]

[docker-mongodb]:https://github.com/nSoftteco/demo_nodejs_auth/wiki/Docker-mongodb-image
[docker-nodejs]:https://github.com/nSoftteco/demo_nodejs_auth/wiki/Docker-nodejs-image

### Deploy demo application NodeJS + MongoDB
You have multiple ways of running your NodeJS applications. One which is to create a container which has all the required data mounted and is linked to mongo container.

Run the following command from project directory.

```
docker run -it --name node -v "$(pwd)":/data --link mongo:mongo -w /data -p 3000:3000 node bash

> node server.js
```
or

```
docker run -it --name automation -v "$(pwd)":/data --link mongo:mongo -w /data -p 3000:3000 node node server.js
```
