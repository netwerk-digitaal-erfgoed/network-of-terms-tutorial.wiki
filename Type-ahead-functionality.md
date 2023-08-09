### Under construction

A strong user requirement is the ability to support type ahead / autocompletion functionality. Due to the nature of the distributed querying this is a requirement that is very hard to support. So far the most common approach is to implement a client-side solutions that performs multiple requests. The results are being processed by the client application and presented in a type ahead like fashion to the user. 

A more back-end oriented approach for supporting type ahead functionality with distributed sources is explored with Ghent University building on the Linked Data Fragments technology. The basic idea is that linked data endpoints support navigation through linked fragments of the data. We have run an experiment with using this as an alternative to SPARQL endpoints. See for an [Autocompletion demo](https://tree.linkeddatafragments.org/demo/autocompletion/) based on the [Tree/LDES approach](https://tree.linkeddatafragments.org/). 

