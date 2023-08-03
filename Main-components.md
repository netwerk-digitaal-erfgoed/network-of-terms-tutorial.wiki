The basic functionality of the Network of Terms consists of three main components:
* [GraphQL API](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/wiki/GraphQL-API) - the core API designed for implementation in other systems
* [Demonstrator](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/wiki/Demonstrator) - a human oriented query interface based on the GraphQL API
* [Reconcilation Service API](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/wiki/Reconciliation-Service-API) - a service to support reconciliation tasks in OpenRefine and other tools

All of these use a central [Catalog](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/wiki/Catalog) component that describes the datasources and queries.

The software is written in TypeScript and requires developer skills to make changes. Changes to the Catalog however can be done by anybody who is familiar with making changes to JSON-objects and SPARQL-queries and requires no advanced programming skills. 

Following the instructions in this tutorial should make it possible to run your local version of the Network of Terms configured with your own choice of terminology sources.  