This pages describes the basic functionality of the Network of Terms. 

The core feature of the Network of Terms is providing an GraphQL API that can be implemented by other systems. In order to demonstrate it's capabilities we provided a client application called the demonstrator. Unintended this demo website has become the human face of the Network of Terms and is visited very often by humans who have can not use the API in within their own system. 

The demonstrator can be found at official [Network of Terms](https://termennetwerk.netwerkdigitaalerfgoed.nl/) home page.
The home page is available in Dutch and English and the FAQ pages provide detailed information geared at different audiences. Note that the language support for querying is still limited to the primary language configured in the catalog, dynamically switching between languages for searching is not yet supported. 

Below is an example of basic search query:

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-workshop/assets/8688107/7360d86b-7725-4042-b702-91195261f20a)

See the [results](https://termennetwerk.netwerkdigitaalerfgoed.nl/?q=pink+floyd&datasets=https://data.muziekweb.nl/MuziekwebOrganization/Muziekweb/sparql/Muziekweb%23mw-personengroepen) on the live site.    

It is possible to use wildcards, special tokens and boolean operators, but be careful not every source will react in the same way, so results can sometimes be unexpected. A lot of effort has been put in harmonizing the overall behaviour, more on this topic later on.

The Nework of Terms also offers the option to a reverse search, so start with a URI and find the reference to its definition. This function is call the lookup function and works for every available URI in the data source configured in the Network of Terms.

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-workshop/assets/8688107/4b2140e3-8020-45e3-8f92-7993f9d66aed)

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