Follow the following steps to run the GraphQL API of the Network of Terms. 

Instructions for running the software in a **Node environment**: 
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

Instructions for running the server in a **Docker environment**: 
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
It takes a short while to start the server, when it is up you'll see a message that says `Server listening at http://0.0.0.0:3123`.

**Work-around** for Windows users who don't get results when doing an GraphQL query, set the following environment variable before you run `nmp run dev`:
```
set CATALOG_PATH=../network-of-terms-catalog/catalog
```

Open your browser and go to [http://localhost:3123/](http://localhost:3123/), you should see the GraphQL Playground. You are now running the API on your local machine! 

<html><div align="right"><a href="./Running-the-demonstrator">Next section</a></div></html>