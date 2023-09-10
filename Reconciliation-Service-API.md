Reconciliation is the process of matching your data with data from external sources. OpenRefine is one most popular tools to support this process, it's free to [download](https://openrefine.org/download). OpenRefine is an open-source desktop application for data cleanup and transformation to other formats, an activity commonly known as data wrangling. Learn more about the reconciliation process on the [OpenRefine website](https://openrefine.org/docs/manual/reconciling). 

The Network of Terms offers a Reconciliation Service API that is compliant with the [specifications published by the W3C Entity Reconciliation Community Group - version 0.2](https://www.w3.org/community/reports/reconciliation/CG-FINAL-specs-0.2-20230410/). Through this Reconciliation Service API most of the configured data sources are available for reconciliation tasks in tools that support these specifications, such as OpenRefine. The Network of Terms provides a Reconciliation Service API for most of the configured sources, this is part of the default configuration settings in the [Catalog](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/wiki/Catalog). When a source offers its own Reconciliation Service API, like Wikidata, you can choose not to duplicate this feature via the Network of Terms.
  
The following GraphQL query list all the available Reconciliation API endpoints of the Network of Terms:
```graphql
# List available terminology sources and their Reconciliation Service endpoints
query sources {
  sources {
    name
    uri
    description
    features {
      type
      url
    }
  }
}
```

The resulting JSON-objects show the source list with an additional feature information. The URL paired with the RECONCILIATION type field is the address of the Reconciliation Service endpoint for this source. See the sample below, which shows the results of on of the sources: 

```json
{
  "name": "Muziek: personen en groepen",
  "uri": "https://data.muziekweb.nl/MuziekwebOrganization/Muziekweb/sparql/Muziekweb#mw-personengroepen",
  "description": "Artiesten, zowel personen als groepen, in de collectie van Muziekweb",
  "features": [
    {
      "type": "RECONCILIATION",
      "url": "https://termennetwerk-api.netwerkdigitaalerfgoed.nl/reconcile/https://data.muziekweb.nl/MuziekwebOrganization/Muziekweb/sparql/Muziekweb%23mw-personengroepen"
    }
  ]
}
```

The Reconciliation endpoint can be used in tools like OpenRefine. 

### Demonstration with OpenRefine
The following screenshots show a reconcile process with the data source show above in OpenRefine executed on a list of composers extracted from Wikidata (also available in the `examples` directory of this tutorial).

* load the example dataset via the URL `https://raw.githubusercontent.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/main/examples/sample-list-of-composers-from-wikidata.csv` in OpenRefine and start a new project
* select the "Reconcile > Start reconciling..." option in the itemLabel column
* choose the option "Add standard service" and add the Reconciliation Service endpoint URL found in the result set above (this configuration step is only needed once per source)

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/f8ece343-3956-480d-869e-207aaa8cfa18)

* make sure that the options are according to this screenshot:

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/01aac5f2-d2d1-4a50-a4c4-86a347972abb)

* be sure to check the 'Reconcile against no particular type' option (otherwise you will get no results)
* hit "Start reconciling..." and be patient! The Reconciliation API of the Network of Terms will no query the source for each term.

The result should look like this:

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/2c4f75e1-00b0-4a99-b884-c7ffaf4908a6)

 <html><div align="right"><a href="./Run-your-own-instance">Next section</a></div></html>