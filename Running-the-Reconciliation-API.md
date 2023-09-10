Follow the following steps to run the Reconciliation Service API of the Network of Terms. 

Instructions for running the software in a **Node environment**: 
```bash
# download a copy of the software
git clone https://github.com/netwerk-digitaal-erfgoed/network-of-terms.git

# change directory to the top level of the repository
cd network-of-terms

# install the required node modules
# this takes a short while to finish and should report no errors
npm install

# change directory to Reconciliation package
cd packages/network-of-terms-reconciliation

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

# change directory to Reconciliation package
cd packages/network-of-terms-reconciliation

# start the server
npm run dev
``` 
It takes a short while to start the server, when it is up you see a message that says `Server listening at http://0.0.0.0:3123`.

The reconciliation endpoints will be available at `http://localhost:3123/reconcile/{distribution URI}`, for example [http://localhost:3123/reconcile/https://data.netwerkdigitaalerfgoed.nl/rkd/rkdartists/sparql](http://localhost:3123/reconcile/https://data.netwerkdigitaalerfgoed.nl/rkd/rkdartists/sparql).

You can use these local endpoints now for your refinement process as described in the section [Reconciliation Service API](Reconciliation-Service-API). 

<html><div align="right"><a href="./Configuring-the-catalog">Next section</a></div></html>