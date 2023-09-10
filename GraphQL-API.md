### About GraphQL

[GraphQL](https://en.wikipedia.org/wiki/GraphQL) is a query language for APIs, and a runtime for executing those queries using a type system based on the definition of the data. It was developed by Facebook in 2012 and was released as an open-source project in 2015. GraphQL provides a more efficient, flexible, and powerful alternative to the traditional REST API.

Unlike REST where you have to hit different endpoints to get various pieces of data, with GraphQL, you send a query to a single endpoint specifying exactly what you need, and you'll get exactly that. This means less over-fetching and under-fetching of data. You can query a GraphQL schema for details about itself. This aids in auto-generating documentation and creating dynamic clients. Thanks to its introspective nature, there are developer tools available like GraphiQL, which can be used as a playground.

### Playground

To get familiar with the GraphQL API itself a GraphiQL-based [GraphQL Playground](https://termennetwerk-api.netwerkdigitaalerfgoed.nl/graphiql#) is available at the NDE Network of Terms service. The Playground opens with the following screen

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/79cdb468-9caa-4004-8417-7ecde542d5ea)

The API is self documented and more information on the schema, the fields and the default values can be found by navigating through the documentation available in the upper left corner (see red circle).

### List available sources
Every search or lookup query requires an URI of one or more sources to query. To find information on the available sources, you can use the following simple query:

```graphql
query sources {
  sources {
    name
    uri
    description
  }
}
```
Paste this query in the editor of the Playground and execute the query by hitting the run button (see green circle above)

A JSON-object is returned with an array of sources with a name, URI and description. 


> _When editing the field list of the query you will notice a type ahead function that shows all available fields for the current context. You can use this to explore the additional data available in the API._

### Query a single source
In order to replicate the search query used in the [Demonstrator](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/wiki/Demonstrator) section - which also uses the GraphQL API - we will use the URI of the 'Muziek: personen en groepen' (=Dutch for 'Music: persons and groups') source in the following search query:

```graphql
# Query a specific source 
query {
  terms(
    sources: ["https://data.muziekweb.nl/MuziekwebOrganization/Muziekweb/sparql/Muziekweb#mw-personengroepen"]
    query: "Pink Floyd"
  ) {
    source {
      uri
    } 
    result {
      ... on Terms {
        terms {
          uri
          prefLabel
          scopeNote
        }
      }
    }
  }
}
```

The result is a list of matching terms described with a URI, preferred label and scope note. 

### Query multiple sources
Multiple sources can be queried simultaneously by expanding the list of sources to query. The following query searches for 'Roger Waters' via MuziekWeb and Wikidata.

```graphql
# Query a multiple sources
query {
  terms(
    sources: [
       "https://data.muziekweb.nl/MuziekwebOrganization/Muziekweb/sparql/Muziekweb#mw-personengroepen",
       "https://query.wikidata.org/sparql#entities-persons"
    ]
    query: "Roger Waters"
    queryMode:OPTIMIZED
  ) {
    source {
      uri
    } 
    result {
      ... on Terms {
        terms {
          uri
          prefLabel
          scopeNote
        }
      }
    }
  }
}
```

### Timeout handling
Because the Network of Terms executes federated queries over external sources response times depend on the performance of remote SPARQL endpoints. To keep control over the process, a timeout interval can be specified in the query. The actual measured response times are included in the result array. 

When the timeout limit is hit an error message is set, in this case the reported response times are based on the timeout limit and the time spent on internal processing. 

Use the following query in the Playground to play around with different value for the timeout parameter and see the results.

```graphql
query {
  terms(
    sources: [
     "https://data.muziekweb.nl/MuziekwebOrganization/Muziekweb/sparql/Muziekweb#mw-personengroepen",
     "https://query.wikidata.org/sparql#entities-persons"
    ]
    query: "Roger Waters"
    queryMode:OPTIMIZED
    timeoutMs:1000
  ) {
    source {
      uri
    } 
    result {
      ... on Terms {
        terms {
          uri
          prefLabel
        }
      }
      ...on Error {
        message
      }
    }
    ...on TermsQueryResult {
      responseTimeMs 
    }
  }
}
```

### Lookup query
The GraphQL API also offers a lookup function that reports on details about a URI that has been found in previous searches. The result shows the source where the URI comes from and its description in a harmonized SKOS format. The following query demonstrates this functionality.


```graphql
# Look up the resource description of a URI
query {
  lookup(
    uris: ["https://data.muziekweb.nl/Link/M00000086786"],
  ) {
    uri
    source {
      ... on Source {
        uri
        name
      }
    }
    result {
      ... on Term {
        uri
        prefLabel
        scopeNote
      }
    }
  }
}
```

The relation between URI and source is configured statically in the Catalog based on the assumption that URIs in a source can be recognized by a static prefix. See the Catalog section for more details. 

### Source code
The source of the GraphQL API can be found in the [graphql package of the network-of-terms repository](https://github.com/netwerk-digitaal-erfgoed/network-of-terms/tree/master/packages/network-of-terms-graphql). 

<html><div align="right"><a href="./Demonstrator">Next section</a></div></html>
