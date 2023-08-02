This pages describes the basic functionality of the Network of Terms. 

The core feature of the Network of Terms is providing an GraphQL API that can be implemented by other systems. In order to demonstrate it's capabilities we provided a client application called the demonstrator. Unintended this demo website has become the human face of the Network of Terms and is visited very often by humans which have no capabilities for implementing the API in with their system. 

The demonstrator can be found at official [Network of Terms](https://termennetwerk.netwerkdigitaalerfgoed.nl/) home page.
The home page in available in Dutch and English and the FAQ pages provide detailed information geared at different audiences. Note that the language support is still limited to the primary language that is configured in the catalog, dynamically switching between languages for searching is not yet supported. 

Below is an example of basic search query:

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-workshop/assets/8688107/7360d86b-7725-4042-b702-91195261f20a)

See the [results](https://termennetwerk.netwerkdigitaalerfgoed.nl/?q=pink+floyd&datasets=https://data.muziekweb.nl/MuziekwebOrganization/Muziekweb/sparql/Muziekweb%23mw-personengroepen) on the live site.    

It is possible to use wildcards and boolean operators but be careful not every source will react in the same way, so results can sometime be unexpected. A lot of effort has been put harmonizing the overall behaviour, more on this topic later on.