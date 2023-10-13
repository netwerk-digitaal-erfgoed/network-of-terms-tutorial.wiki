### Introduction to the Catalog

The Catalog is the core component of the Network of Terms. Adding new terminology sources to the Network of Terms is only a matter of making changes to the Catalog configuration. **No changes of the code itself are necessary!** The Catalog only exists of files containing JSON-LD objects or SPARQL queries.   

To make changes to the Catalog it is important to understand the structure and data model behind it. 

The Catalog is part of the [network-of-terms repository](https://github.com/netwerk-digitaal-erfgoed/network-of-terms) and is a separate package located in `packages/network-of-terms-catalog`. The Catalog has the following file structure:
```
* catalog/
  * publishers.jsonld     # definition of organizations that publish data sources
  * datasets/
    * <ds_name_n>.jsonld  # dataset definition for each data source
  * queries/
    * search/
      * <qname_n>.rq      # SPARQL queries for searching
    * lookup/
      * <qname_n>.rq      # SPARQL queries for lookups
```

### Data Model
The image below pictures the data model of the Catalog describing the classes and the most relevant attributes. It also shows how the links between the files above are made.

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/72b74bb4-bb68-46cf-b12e-eea0383c910b)

### Definition of dataset publishers
Every publisher of a dataset needs to have a unique id defined in the `publishers.jsonld`. The linked data in this file is based on the Schema.org vocabulary. Below is an example showing the purpose of the fields as values, followed by a real example from the Getty source.

```json
{
  "@context": "https://schema.org/docs/jsonldcontext.jsonld",
  "@graph": [
    {
      "@id": "UNIQUE IDENTIFIER FOR THE ORGANIZATION PREFERABLY A URI/URL",
      "@type": "FIXED VALUE: Organization",                                
      "name": "FULL NAME OF THE ORGANIZATION",
      "alternateName": "OPTIONAL SHORT NAME OR ABBREVIATION"
    },
    {
      "@id": "http://www.getty.edu/research/",
      "@type": "Organization",                                
      "name": "Getty Research Institute",
      "alternateName": "Getty"
    },
    {
      "//comment":"REPEAT FOR ALL UNIQUE PUBLISHERS OF DATASETS"
    }
  ]
}
```

### Definition of datasets
For each terminology source that is connected to the Network of Terms a dataset description is needed. Each dataset description is described in a separate file for each source using the Schema.org vocabulary. Typically these files are located in the `./datasets` directory. As the data model shows, the dataset description describes the important types `Dataset` and `Datadownload`. 

The definition of the `Dataset` consists of the following entries (the values contain descriptions in this example):

```json
{
  "@context": "https://schema.org/docs/jsonldcontext.jsonld",
  "@id": "UNIQUE IDENTIFIER FOR THE DATASET A REAL URI OR MINTED VERSION, EXAMPLE: http://vocab.getty.edu/aat/materials",
  "@type": "FIXED VALUE: Dataset",
  "name": [
    {
      "@language": "LANGUAGE CODE: nl, en, other..",
      "@value": "FULL NAME OF THE DATA SOURCE"
    }
  ],
  "alternateName": [
    {
      "@language": "LANGUAGE CODE: nl, en, other..",
      "@value": "SHORT NAME NAME OF THE DATA SOURCE"
    }
  ],
  "creator": [
    {
      "@id": "IDENTIFIER OF THE PUBLISHER AS DEFINED IN publisher.jsonld"
    }
  ],
  "url": [ 
    "LIST OF ONE OR MORE PREFIXES THAT IDENTIFY THE URIs THAT CAN BE FOUND IN THIS SOURCE, EXAMPLE: http://vocab.getty.edu/aat/"
  ],
  "description": [
    {
      "@language": "LANGUAGE CODE: nl, en, other..",
      "@value": "INFORMATIVE DESCRIPTION OF THE DATA SOURCE FOR HUMAN REFERENCE"
    }
  ],
  "inLanguage": [ 
    "REQUIRED FIELD: LANGUAGE TAG OF THE LANGUAGE IN WHICH THE RESULTS ARE BEING RETURNED - NOTE: THIS IS DETERMINED BY THE QUERIES, THIS FIELD IS ONLY PASSED TO THE API OUTPUT FOR DOCUMENTATION PURPOSES"
  ], 
  "distribution": [
    "DEFINITION OF THE DataDownload -- SEE NEXT SECTION"
  ]
}
```

_Note: The `url` definition determines the behaviour of the lookup function. In this example url is defined as `http://vocab.getty.edu/aat/`. All lookup queries for URIs that start with this prefix will be executed on the sparql endpoint belonging to this data source._  

The second part of the dataset description defines the `DataDownload`, this is the critical part and should be defined carefully.
```json
    {
      "@id": "UNIQUE ID FOR THIS DATA DOWNLOAD ENDPOINT, CAN BE A MINTED URI, EXAMPLE: http://vocab.getty.edu/aat/sparql/materials",
      "@type": "FIXED VALUE: DataDownload",
      "contentUrl": "URL OF THE SPARQL ENDPOINT - SHOULD EXISTS!, EXAMPLE: http://vocab.getty.edu/sparql",
      "encodingFormat": "FIXED VALUE: application/sparql-query",
      "potentialAction": [
        {
          "@type": "FIXED VALUE: SearchAction",
          "query": "PATH TO THE SPARQL QUERY FOR SEARCHING IN THE DATA SOURCE, EXAMPLE: file://catalog/queries/search/aat-materials.rq"
        },
        {
          "@type": "FIXED VALUE: FindAction",
          "query": "PATH TO THE SPARQL QUERY FOR FINDING URI DEFINITIONS IN THE DATA SOURCE, EXAMPLE: file://catalog/queries/lookup/aat.rq"
        },
        {
          "//comment": "USE THE VALUES BELOW FOR ALL DATA SOURCE - DO NOT MODIFY, IT GENERATES THE RECONCILIATION SERVICE ENDPOINT FOR EACH SOURCE",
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
``` 
_Note: When running the Reconciliation Service in a local setting the `urlTemplate` needs to point to an endpoint on localhost_ 

Have a look at [the original dataset definition](https://github.com/netwerk-digitaal-erfgoed/network-of-terms/blob/master/packages/network-of-terms-catalog/catalog/datasets/aat-materials.jsonld) used for this example to get a better idea of the final result. 

The SPARQL queries that are referenced in this JSON-LD file ([aat-materials.rq](https://github.com/netwerk-digitaal-erfgoed/network-of-terms/blob/master/packages/network-of-terms-catalog/catalog/queries/search/aat-materials.rq), [aat.rq](https://github.com/netwerk-digitaal-erfgoed/network-of-terms/blob/master/packages/network-of-terms-catalog/catalog/queries/lookup/aat.rq)) will be explained in [the next section](Making-changes-to-the-queries) where we start playing around with them.

<html><div align="right"><a href="./Making-changes-to-the-queries">Next section</a></div></html>