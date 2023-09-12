### General operations on the search string

Because of the federated nature of the Network of Terms search queries will be treated differently by each endpoint resulting in results that are some hard to understand and evaluate. Boolean operators, wildcards, upper/lower case, special characters can be treated different for each implementation. In order to get some form of standard behaviour we have decided to do preprocessing on the search string. 

See [query_mode.ts](https://github.com/netwerk-digitaal-erfgoed/network-of-terms/blob/master/packages/network-of-terms-query/src/search/query-mode.ts) for the details on the code of the preprocessor. Basically it comes down to transform the input string to lower case and trim the spaces. The result is available as `?query` which injected in the sparql query on run time. For dealing with Virtuoso enpoints a second processor creates a `?virtuosoQuery` variable that handles single quotes and boolean operators so that the Virtuoso full text engine can deal with it. The Query API has the processors turned on through the default setting `QUERY_MODE=OPTIMIZED`. Setting the QUERY_MODE to RAW will just pass the search string to the `?query` and `virtuosoQuery` variables.   

### Using full text search capabilities

For performance reasons we strongly advices to use the full text search capabilities of the individual endpoints instead of using the default SPARQL `CONTAINS()` command. The way do this depends on the triplestore software and is often configured differently for each implementation. Try to find some documentation or examples for full text querying published by the source provider or contact the source provider for more details.

So far we have found the following examples of that deploy full text search capabilities:

* **GraphDB - Lucene FTS plugin (deprecated)**

Used in Getty sparql endpoint serving AAT, GTN and others:

`?uri luc:term ?query` 

`luc:term`: Brief, includes all terms (prefLabels and altLabels) and subject ID (default)

`luc:text`: Full, includes all terms, qualifiers, subject ID, and scope notes.


* **GraphDB - Lucene connector**:

If the Lucene connector is configured the available indexes can be listed in the following way:
```
PREFIX luc: <http://www.ontotext.com/connectors/lucene#>
SELECT ?cntUri ?cntStr {
  ?cntUri luc:listConnectors ?cntStr .
}
```

* **GraphDB - Elasticsearch connector**:

If the Elasticsearch connector is configured the available indexes indexes can be listed in the following way:
```
PREFIX elastic: <http://www.ontotext.com/connectors/elasticsearch#>
SELECT ?cntUri ?cntStr {
  ?cntUri elastic:listConnectors ?cntStr .
}
```

Searching by using one of the indexes is shown in this example from the [SemOpenAlex endpoint](https://semopenalex.org/sparql):
```
?search a elastic-index:semopenalex-authors ;
   elastic:query ?query ;
   elastic:entities ?uri .
?uri elastic:score ?score .
```

See for more info https://graphdb.ontotext.com/documentation/10.0/graphdb-connectors.html

* **Apache Jena Fuseki**

Example for using the Lucene implementation with a Fuseki endpoint:

`(?uri ?score) text:query (<field1>...<fieldn> ?query 100)`

You can dynamically specify the search fields, the options are depended on the configuration file for the creating the indexes.

See more info https://jena.apache.org/documentation/query/text-query.html

* **Virtuoso**

Example for using the full text index search on Virtuoso sparqlendpoints:

`?label <bif:contains> ?virtuosoQuery`

The results depend on the full text index configuration, see for more details https://docs.openlinksw.com/virtuoso/rdfsparqlrulefulltext/

* **Wikidata**

For Wikidata a special query service is offered 
```
bd:serviceParam mwapi:search ?query # title
bd:serviceParam mwapi:srsearch ?query # fulltext
```
An example of the use of the search operators:
``` 
    SERVICE wikibase:mwapi {
        bd:serviceParam wikibase:endpoint "www.wikidata.org" .
        bd:serviceParam wikibase:api "Search" .
        bd:serviceParam mwapi:language "nl" .
        bd:serviceParam mwapi:search ?query .
        ?item wikibase:apiOutputItem mwapi:title .
    }
```

See https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual/MWAPI for more information.

Also discuss the queryMode parameter and the ?virtuosoQuery parameter

<html><div align="right"><a href="./Type-ahead-functionality">Next section</a></div></html>