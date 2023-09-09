### Introduction en requirements
Running your own instance of the GraphQL API en Demonstrator is quite easy. It is the perfect way to get a better understanding of the flexibility and powerful capabilities of the Catalog.

The easiest way to run the software locally is by directly running it in [Node](https://nodejs.org/en). A Node version 16.x or 18.x is required, **using Node version 20.x leads currently to errors**. If you are new to Node you should consider installing it through the Node Version Manager, see [detailed instructions in this article](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/). 

It is also possible to run the software as containers using `docker compose`. See the instructions for setting this up on in [the official Docker Compose repository](https://github.com/docker/compose).

Follow the instructions on these pages once you have a Node or Docker Compose environment available:

* [Running the GraphQL API](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/wiki/Running-the-GraphQL-API)
* [Running the Demonstrator](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/wiki/Running-the-Demonstrator)
* [Running the Reconciliation Service API](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/wiki/Running-the-Reconciliation-API)

For practical reasons we advise to start with copying the network-of-terms-tutorial repository and use this as the default working directory for all the next steps. All the examples will assume you have installed the software within the tutorials directory. See [Install Git](https://github.com/git-guides/install-git) for instruction on how to install git on your system.


```
# copy the Tutorial repository to have easy access to the example files
git clone https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial.git

# use the Tutorial directory a starting point for the next steps
cd network-of-terms-tutorial
```

<html><div align="right"><a href="./Running-the-GraphQL-API">Next section</a></div></html>