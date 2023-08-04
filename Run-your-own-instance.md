### Introduction en requirements
Running your own instance of the GraphQL API en Demonstrator is quite easy. It is the perfect way to get a better understanding of the flexibility and powerful capabilities of the Catalog.

The easiest way to run the software locally is by directly running it in [Node](https://nodejs.org/en). A Node version of 16 or higher is required. If you are new to Node you should consider installing it through the Node Version Manager, see [detailed instructions in this article](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/). 

It is also possible to run the software as containers using `docker compose`. See the instructions for setting this up on in [the official Docker Compose repository](https://github.com/docker/compose).

### Running the GraphQL API

Follow the following steps for running the GraphQL API. 

Instructions for running the software in a Node environment: 
```bash
# download a copy of the software
git clone https://github.com/netwerk-digitaal-erfgoed/network-of-terms.git

# change directory to the top level of the repository
cd network-of-terms

# install the required node modules
# this takes a short while to finish and should report no errors
npm install

# change directory to GraphQL package
cd packages/network-of-terms-graphql

# start the server
npm run dev
```

Instructions for running the server in a Docker environment: 
```bash
# download a copy of the software
git clone https://github.com/netwerk-digitaal-erfgoed/network-of-terms.git

# change directory to the top level of the repository
cd network-of-terms

# start the Docker image
docker compose run --service-ports --rm node

# if the container has started successfully you should see '/app $' as a new prompt

# install the required node modules, 
# this takes a short while to finish and should report no errors
npm install

# change directory to GraphQL package
cd packages/network-of-terms-graphql


# start the server
npm run dev
``` 

