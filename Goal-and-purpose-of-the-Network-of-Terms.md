The Network of Terms is developed as a simple search api to query one or more terminology sources. To build meaningful linked data we want URIs in stead of strings in our data. To find the best matching URIs for our string we query external sources like the Getty AAT, Wikidata, EuroVoc or any other terminology source configured for searching with the Network of Terms. 

The Network of Terms uses realtime federation technology (based on the [Comunica Framework](https://comunica.dev/)) to query a selection of sources. It harmonizes and integrates the results in an ordered result list made available through a [GraphQL](https://graphql.org/) API. The querying and collection of data always takes place in realtime, no data is collected in advance. 

The Network of Terms requires terminology sources to be publicly available through a [SPARQL](https://www.w3.org/TR/sparql11-overview/) endpoint. The query results are mapped to [SKOS](https://www.w3.org/2004/02/skos/) properties using SPARQL CONSTRUCT queries. The main goal of the software is to provide an API that can be reused in other systems to gain easy access to external terminology sources without the burden of maintaining individual connections to all the sources.   

The picture below shows an overview of the main data flow. 

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-workshop/assets/8688107/1956c832-9979-4038-86ba-8cea53097368)

The Network of Terms queries multiple SPARQL endpoints in real time. In order to keep the response times low we strongly advices to use the full text search capabilities of the individual endpoints. The way do this is depended on the triplestore software (like Virtuoso, GraphDB, Fuseki etc) and can even be configured differently for each implementation. Try to find some documentation or examples for full text querying published by the source provider or contact the source provider for more details.    