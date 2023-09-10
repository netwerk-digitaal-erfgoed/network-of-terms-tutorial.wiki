To creating your own catalog, copy the `empty-catalog` structure in the examples directory to your new catalog, for example `demo-catalog`. 

Create the `publishers.jsonld` file with only the data for DNB as we used in the [previous section](Adding-a-new-data-source).

Copy the files `gnd-persons.jsonld`, `gnd-persons-search.rq` and `gnd-persons-lookup.rq` to the right place in the demo-catalog as shown in the image below:

![afbeelding](https://github.com/netwerk-digitaal-erfgoed/network-of-terms-tutorial/assets/8688107/bf284f1e-5adb-4e13-afcf-660dd66fd38e)

The following instructions assume you have already installed the `network-of-terms` code, if not look at [Running the GraphQL API](Running-the-GraphQL-API). We assume here it is installed within the network-of-terms-tutorial directory. 

Copy (recursive) the demo-catalog into the network-of-terms-catalog package:
```
cp -r examples/demo-catalog network-of-terms/packages/network-of-terms-catalog
```
(use `xcopy /E /H` in a Windows environment)

Go to the root of the Network of Terms repository and fire up the Network of Terms through either the Node environment or Docker environment as described below. 

When using the **Node environment**: 
```
# change directory to GraphQL package
cd packages/network-of-terms-graphql

# set an environment variable relative to the GraphQL package to make the new catalog known to the code
CATALOG_PATH=../network-of-terms-catalog/demo-catalog
export CATALOG_PATH

# run the server
npm run dev
```
When using the **Docker environment**:
```
# start the docker container
docker compose run --service-ports --rm node

# install the node modules
npm install

# change directory to GraphQL package
cd packages/network-of-terms-graphql

# set an environment variable relative to the GraphQL package to make the new catalog known to the code
CATALOG_PATH=../network-of-terms-catalog/demo-catalog
export CATALOG_PATH

# run the server
npm run dev
```

In the `examples` directory you find other catalog definitions such as:
* zbw-catalog: a catalog with terminology sources available through the [ZBW (Leibniz Information Centre for Economics) Linked Data space](http://zbw.eu/beta/sparql-lab/about/)
* dbpedia-catalog: a demo for DBpedia sources (Places, Persons), run against the old [TriplyDB DBpedia](https://triplydb.com/DBpedia-association/dbpedia) version.
* semopenalex-catalog: a demo for the SemOpenAlex resources (Concepts, Authors, Works) available at https://semopenalex.org/

<html><div align="right"><a href="./Advanced-topics">Next section</a></div></html>
