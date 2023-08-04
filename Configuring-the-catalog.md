### Introduction to the Catalog

The Catalog is the core component of the Network of Terms. Adding new terminology sources to the Network of Terms is only a matter of making changes to the Catalog configuration. **No changes of the code itself are necessary**. The Catalog only exists of JSON-LD files and SPARQL queries.   

To make changes to the Catalog it is important to understand the structure and data model behind it. 

The Catalog is part of the network-of-terms source code and is a separate package located in `packages/network-of-terms-catalog`. The Catalog has the following file structure:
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

The image below pictures the data model of the Catalog describing the classes and the most relevant attributes. It also shows how the links between the files above are made.

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/72b74bb4-bb68-46cf-b12e-eea0383c910b)
