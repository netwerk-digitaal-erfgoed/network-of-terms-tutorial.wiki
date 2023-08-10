### Running the Demonstrator

Follow the following steps for running the Demonstrator. 

Instructions for running the software in a Node environment: 
```bash
# download a copy of the software
git clone https://github.com/netwerk-digitaal-erfgoed/network-of-terms-demo.git

# change directory to the top level of the repository
cd network-of-terms-demo

# install the required node modules
# this takes a short while to finish and should report no errors
npm install

# start the server
npm run dev
```

Instructions for running the server in a Docker environment: 
```bash
# download a copy of the software
git clone https://github.com/netwerk-digitaal-erfgoed/network-of-terms-demo.git

# change directory to the top level of the repository
cd network-of-terms-demo

# start the Docker image
docker compose run --service-ports --rm node
``` 
It talks a short while to start the server, when it is up you a screen like this:

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/20c453a8-a7f5-49f9-af76-2cb5edfe464a)

Take note of the exact port number, when running multiple docker containers this could differ from the port number used in this example. Open your browser and go to http://localhost:{port-number}/, you should see the Demonstrator client.

If you have already started the GraphQL API the list for terminology sources should show all the available sources.  

<html><div align="right"><a href="./Running-the-Reconciliation-API">Next section</a></div></html>