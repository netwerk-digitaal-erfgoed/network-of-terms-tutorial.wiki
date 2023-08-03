In order to get familiar with the GraphQL API itself a [GraphQL Playground](https://termennetwerk-api.netwerkdigitaalerfgoed.nl/graphiql#) is available.

All search or lookup queries require a URI of one or more sources to query. To find source URI you can run a simple query like this:

```graphql
query sources {
  sources {
    name
    uri
    description
  }
}
```