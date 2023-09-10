### Introduction
The core feature of the Network of Terms is providing a GraphQL API that can be implemented by other systems. In order to demonstrate it's capabilities we provided a client application called the demonstrator. Unintended this demo website has become the human face of the Network of Terms and is visited very often by humans who can not use the API within their own system. 

The demonstrator can be found at the [NDE Network of Terms](https://termennetwerk.netwerkdigitaalerfgoed.nl/) home page (it's also part of the software).
The home page is available in Dutch and English and the FAQ pages provide detailed information geared at different audiences. Note that the language support for querying is still limited to the primary language configured in the Catalog, dynamically switching between languages for searching is not yet supported. 

### Searching for terms
Below is an example of basic search query:

[![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-workshop/assets/8688107/7360d86b-7725-4042-b702-91195261f20a)](https://termennetwerk.netwerkdigitaalerfgoed.nl/?q=Pink+Floyd&datasets=https://data.muziekweb.nl/MuziekwebOrganization/Muziekweb/sparql/Muziekweb%23mw-personengroepen)

See the [results](https://termennetwerk.netwerkdigitaalerfgoed.nl/?q=pink+floyd&datasets=https://data.muziekweb.nl/MuziekwebOrganization/Muziekweb/sparql/Muziekweb%23mw-personengroepen) on the live site.    

_Note: It is possible to use wildcards, special tokens and boolean operators, but be careful as not every source will react in the same way, so results can sometimes be unexpected. A lot of effort has been put in harmonizing the overall behaviour, more on this topic later on._

### Lookup queries
The Network of Terms also offers the option of a reverse search, so starting with an URI results in a reference to its definition. This function is called the lookup function and works for every available URI in the data source configured in the catalog of the Network of Terms.

[![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/d6a36d27-a21b-469f-b040-bf58b3cee993)](https://termennetwerk.netwerkdigitaalerfgoed.nl/lookup?uri=https://data.muziekweb.nl/Link/M00000086786)

### Navigating through the results
When querying data sources that describe hierarchical data (narrower/broader terms) the UI uses the lookup function to navigate through the hierarchy. 

[![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/729fb46f-1ef0-4068-b0ef-af7ff4e2a0e7)](https://termennetwerk.netwerkdigitaalerfgoed.nl/lookup?uri=http://vocab.getty.edu/aat/300012791)

### Source code
The source code of the demonstrator can be found in the [network-of-terms-demo repository](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-demo).

<html><div align="right"><a href="./Reconciliation-Service-API">Next section</a></div></html>