### Requirements for data sources
A next step in changing the Network of Terms configuration to fit your purpose is adding a new data source. It is required that the data can be queried via a SPARQL endpoint. In the context of the Dutch Digital Heritage Network (NDE) we work together with other organizations to help them to publish their data as Linked Data. In some cases we (temporarily) provide facilities to publish the data in a SPARQL endpoint. Using the Network of Terms software and a Catalog configured for Dutch heritage, the NDE provides the NDE Network of Terms service.

In a special case, Geonames, we took the responsibility ourself of harvesting, mapping and running a SPARQL endpoint with a selection of the data as Linked Data (see our [Geonames harverster](https://github.com/netwerk-digitaal-erfgoed/geonames-harvester) for details). The resources are available online (even in RDF) and provided in a stable way by Geonames, so we only needed some supporting infrastructure to enable searching in the data.

### Writing the SPARQL search query
The most difficult (and fun part) of adding a new source is writing the SPARQL query for searching for terms. This is interactive process that is the easiest when done directly on the SPARQL endpoint of the source, or often more convenient, using the [Yasgui SPARQL editor](http://yasgui.triply.cc/). The best way to start with writing a query is of course trying to find an [existing query in the Catalog](https://github.com/netwerk-digitaal-erfgoed/network-of-terms/tree/master/packages/network-of-terms-catalog/catalog/queries/search) that performs a similar task. 

First of all concentrate on the selection of the data, use the `SELECT * WHERE { }` structure to find learn about the data. Look at the available classes in the data and determine the most relevant to use. 

As an example we will create a new query to search for names in the [Integrated Authority File (GND)](https://www.dnb.de/EN/Professionell/Standardisierung/GND/gnd_node.html) of the German National Library (DNB). Although the DNB does not offer an SPARQL endpoint, we found [a beta version offered by ZBW](https://zbw.eu/beta/sparql-lab/about/), the address of the SPARQL endpoint is: `https://zbw.eu/beta/sparql/gnd/query`

The following basic query searches the GND for person names. See the comments in the query for more details.

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX text: <http://jena.apache.org/text#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX gndo:    <https://d-nb.info/standards/elementset/gnd#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

CONSTRUCT {
    ?uri a skos:Concept ;
       skos:prefLabel ?preferredNameForThePerson ;
       skos:altLabel ?variantNameForThePerson ;
       skos:scopeNote ?scopeNote .
}
WHERE {
  # use the available full text index 
  ?uri text:query ?virtuosoQuery .

  # limit the results to the DifferentiatedPerson class
  ?uri a gndo:DifferentiatedPerson .

  # every person should have a preffered name
  ?uri gndo:preferredNameForThePerson ?preferredNameForThePerson .

  # collect optional variant names
  OPTIONAL { ?uri gndo:variantNameForThePerson ?variantNameForThePerson }

  # collect some more data useful for disambiguation
  # the API has no facilities for reporting detailed data
  # but we can build a scopeNote from it
  OPTIONAL { ?uri gndo:dateOfBirth ?dateOfBirth  }
  OPTIONAL { ?uri gndo:placeOfBirth/gndo:preferredNameForThePlaceOrGeographicName ?placeOfBirth }
  OPTIONAL { ?uri gndo:dateOfDeath ?dateOfDeath }
  OPTIONAL { ?uri gndo:placeOfDeath/gndo:preferredNameForThePlaceOrGeographicName ?placeOfDeath }
  BIND( "" as ?s1 ) .
  BIND( IF( BOUND( ?dateOfBirth ), CONCAT ( ?s1, "born in ", STR( ?dateOfBirth ), " " ), ?s1 ) as ?s2 )
  BIND( IF( BOUND( ?placeOfBirth ),CONCAT( ?s2," (", ?placeOfBirth, ") "), ?s2 ) as ?s3 )
  BIND( IF( BOUND( ?dateOfDeath ), CONCAT( ?s3," deceased in ", STR(?dateOfDeath)), ?s3 ) as ?s4)
  BIND( IF( BOUND( ?placeOfDeath ), CONCAT( ?s4," (", ?placeOfDeath, ") " ), ?s4 ) as ?scopeNote ) 
} limit 1000
```
Normally we use a `?query` variable as a place holder in the SPARQL queries, this will be replaced by the actual search term during run time. When you paste this query in the SPARQL editor and replace `?query` variable with an actual string you want to search for and it you should come back with valid results. 

In this case we use a special flavor of the `?query` variable called `?virtuosoQuery`. This was needed to handle multi word search phrases in a more intelligent way by wrapping each word in quotes and join them with and boolean AND clause. This was necessary because the default text:query provided by the SPARQL endpoint use OR logic when searching for multiple terms. 

### Writing the SPARQL lookup query
The lookup query gets a URI or list of URIs as input and collects the available data. Writing this query is trivial, instead of searching in the full text index as done above we just specify which values are valid for the result set, so `?uri text:query ?virtuosoQuery` is replaced with `VALUES ?uri { ?uris }`. At runtime the `?uris` is replaced with the list of URIs to collect data for. 

Both queries [gnd-person-search.rq](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/blob/main/examples/gnd-persons-search.rq) and [gnd-persons-lookup.rq](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/blob/main/examples/gnd-persons-lookup.rq) are available in the `examples` directory.  

### Creating the dataset definition
The final step for adding a new data source is writing a dataset definition that connects all the pieces. The dataset refers to an id of the publisher as defined in the `publishers.jsonld`, so let's start with this. In the publishers.jsonld file we add the following definition to the list:
```json
    {
      "@id": "https://www.dnb.de",
      "@type": "Organization",                                
      "name": "German National Library",
      "alternateName": "DNB"
    }
```
An updated version of the [publishers.jsonld](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/blob/main/examples/publishers.jsonld) with the additional definition for the DNB is available in the `examples` directory.

Now we can describe the dataset itself, a good start is using the [dataset template](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/blob/main/examples/dataset-template.jsonld) in the `examples` directory. A possible setup for the GND Persons dataset could be:
 
```json
{
  "@context": "https://schema.org/docs/jsonldcontext.jsonld",
  "@id": "https://www.dnb.de/gnd#persons",
  "@type": "Dataset",

  "name": [ 
    { 
      "@language": "en", "@value": "Integrated Authority File - Persons" 
    } 
  ],
  "alternateName": [
    {
      "@language": "en", "@value": "GND - Persons"
    }
  ],
  "creator": [
    {
      "@id": "https://www.dnb.de"
    }
  ],
  "url": [ "https://d-nb.info/gnd/" ],
  "description": [
    {
      "@language": "en", "@value": "Differentiated Persons selected from Integrated Authority File (GND) maintained by the German National Library (DNB)"
    }
  ],
  "inLanguage": [ "en" ],
  "distribution": [
    {
      "@id": "https://zbw.eu/beta/sparql/gnd/query#persons",
      "@type": "DataDownload",
      "contentUrl": "https://zbw.eu/beta/sparql/gnd/query",
      "encodingFormat": "application/sparql-query",
      "potentialAction": [
        {
          "@type": "SearchAction", "query": "file://catalog/queries/search/gnd-persons-search.rq"
        },
        {
          "@type": "FindAction", "query": "file://catalog/queries/lookup/gnd-persons-lookup.rq"
        },

        {
          "@type": "Action",
          "target": {
            "@type": "EntryPoint",
            "actionApplication": {
              "@id": "https://reconciliation-api.github.io/specs/latest/",
              "@type": "SoftwareApplication"
            },
            "urlTemplate": "https://termennetwerk-api.netwerkdigitaalerfgoed.nl/reconcile/{distribution}"
          }
        }
      ]
    }
  ]
}
```
This file is also available in the `examples` directory with the name [gnd-persons.jsonld](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/blob/main/examples/gnd-persons.jsonld)

We now have all the pieces together for adding a new source. Copy the files to the following places in the Catalog source code:

```bash
cp examples/publishers.jsonld network-of-terms/packages/network-of-terms-catalog/catalog/publishers.jsonld
cp examples/gnd-persons.jsonld network-of-terms/packages/network-of-terms-catalog/catalog/datasets/gnd-persons.jsonld
cp examples/gnd-persons-search.rq network-of-terms/packages/network-of-terms-catalog/catalog/queries/search/gnd-persons-search.rq
cp examples/gnd-persons-lookup.rq network-of-terms/packages/network-of-terms-catalog/catalog/queries/lookup/gnd-persons-lookup.rq
```
Restart the GraphQL API en Demonstrator and you should see the following result:

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/a1eca05e-a9a2-4b98-bc84-8ea889040e4a)

## TODO: discuss running the tests to check the configuration files 

<html><div align="right"><a href="./Setup-your-own-catalog">Next section</a></div></html>