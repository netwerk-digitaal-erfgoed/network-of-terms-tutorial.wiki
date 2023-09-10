### Introduction to the SPARQL queries

In this example we will look at an existing query and modify it. We will use the [AAT Materials query](https://github.com/netwerk-digitaal-erfgoed/network-of-terms/blob/master/packages/network-of-terms-catalog/catalog/queries/search/aat-materials.rq) which is currently part of the Catalog. This query is used for searching in the Art & Architecture Thesaurus (of the Getty Research Institute) for terms about materials. The current query supports searching in multiple languages but selects only Dutch labels in the results. In this example we will change the query to select English labels.

But before we start making changes to this query we will have a look the general form of the queries. All queries used in the Network of Terms are SPARQL CONSTRUCT queries. These queries have the following structure:
```sparql
CONSTRUCT {
   <rules for mapping the data>
}
WHERE { 
   <rules for selecting the data>
}
LIMIT 1000
```

When executed on a SPARQL endpoint the result will be a valid RDF containing the ?subjects, ?properties and ?objects defined in the `CONSTRUCT` part. The values for the ?objects are determined by the results of the `WHERE` clause, this is where the actual selection of the data takes place. In general we use a `LIMIT` clause (set to 1000 triples in the result set) to avoid waiting for building a very large result set. In the near future we will change this LIMIT to a fix number of _terms_ instead of _triples_ to avoid incomplete result sets.

### WHERE part: selection of the data 
Let's have a closer look at the WHERE part of our example query (reformatted for readability):

```sparql
WHERE {

  # !this is where magic happens!
  # - the ?query parameters is being replaced on runtime by the actual search string
  # - this Getty SPARQL endpoint uses a Lucene index for full text search 
  # - uris are selected that match the search string on prefLabels, altLabels or the subject ID (default)
  # - see more information in http://vocab.getty.edu/doc/#Full_Text_Search
  ?uri luc:term ?query .

  # restrict results to the AAT datasets (often sparql endpoints contain multiple datasets)
  ?uri void:inDataset <http://vocab.getty.edu/dataset/aat>  .
    
  # allow any class that is a subclass of gvn:Subject
  # but ignore the duplicate gvn:Subject itself
  ?uri a ?type .
  ?type rdfs:subClassOf gvp:Subject .
  FILTER (?type != gvp:Subject) .

  # limit results to the "materials" hierarchy (300010357)
  ?uri gvp:broaderPreferred+ <http://vocab.getty.edu/aat/300010357> .

  # read the prefLabel string in the Dutch language
  ?uri skosxl:prefLabel ?prefLabel_uri .
  ?prefLabel_uri skosxl:literalForm ?prefLabel .
  ?prefLabel_uri dcterms:language aat:300388256 . # Dutch (language)

  # gather more information in the same way, if available
  OPTIONAL {
    ?uri skosxl:altLabel ?altLabel_uri .
    ?altLabel_uri skosxl:literalForm ?altLabel .
    ?altLabel_uri dcterms:language aat:300388256 . # Dutch (language)
  }
  OPTIONAL {
    ?uri skos:scopeNote ?scopeNote_uri .
    ?scopeNote_uri rdf:value ?scopeNote .
    ?scopeNote_uri dcterms:language aat:300388256 . # Dutch (language)
  }
  OPTIONAL {
    ?uri rdfs:seeAlso ?rdfs_seeAlso
  }
  OPTIONAL {
    ?uri gvp:broaderPreferred ?broader_uri .
    ?broader_uri skosxl:prefLabel ?broader_uri_skosxl .
    ?broader_uri_skosxl skosxl:literalForm ?broader_prefLabel .
    ?broader_uri_skosxl dcterms:language aat:300388256 . # Dutch (language)
  }
  OPTIONAL {
    ?uri skos:narrower ?narrower_uri .
    ?narrower_uri skosxl:prefLabel ?narrower_uri_skosxl .
    ?narrower_uri_skosxl skosxl:literalForm ?narrower_prefLabel .
    ?narrower_uri_skosxl dcterms:language aat:300388256 . # Dutch (language)
  }
}
```

### CONSTRUCT part: mapping of the data
The CONSTRUCT part takes care of mapping the selected data to [SKOS](https://www.w3.org/2004/02/skos/). In this way the diversity of the source data is harmonized into a standardized vocabulary. This simplifies the process of interpretation by other systems. The CONSTRUCT part of the query shows a fairly straightforward mapping from the earlier selected data to the simplified SKOS model.  

```sparql
CONSTRUCT {
    ?uri a skos:Concept ;
        skos:prefLabel ?prefLabel ;
        skos:altLabel ?altLabel ;
        skos:scopeNote ?scopeNote ;
        rdfs:seeAlso ?rdfs_seeAlso ;
        skos:broader ?broader_uri ;
        skos:narrower ?narrower_uri .
    ?broader_uri skos:prefLabel ?broader_prefLabel .
    ?narrower_uri skos:prefLabel ?narrower_prefLabel .
}
```
It should be noted that a loss of semantic accuracy will occur in this transformation, especially when the original data is described in another vocabulary like Schema.org, Linked Art or Wikidata. This is not a problem as long as the data is only used to support the discovery process. For serious reuse of the data the original data should be dereferenced directly from the URI or queried in the SPARQL endpoint.

### Change the query
For demonstration purposes we will change the AAT Materials query and change the Dutch language (`aat:300388256`) restriction into English (`aat:300388277`). The file [aat-materials.rq](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/blob/main/examples/aat-materials-with-en-labels.rq) in the `example directory` shows the result. 

Copy this file into catalog with the following command from the root of the `network-of-terms-tutorial` directory: 

```
cp examples/aat-materials.rq network-of-terms/packages/network-of-terms-catalog/catalog/queries/search/
```
(or `copy` in Windows environment)

Now restart the GraphQL API server and Demonstrator and search for the term 'wood' (in the AAT Materials source), you should a long list of results with English labels and descriptions, looking like this one below. 

![image](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/4426228e-d4b2-4c34-866b-2fc902aac88a)

_Note: you will see the similar results when you search with the Dutch word 'hout'. This is because the full text search index has indexed the labels in all available languages. Check the source to see which languages are available._ 

<html><div align="right"><a href="./Adding-a-new-data-source">Next section</a></div></html>

