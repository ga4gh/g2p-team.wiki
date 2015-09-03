# G2P '/genotypephenotype/search' experiences

## Summary
We extended the GA4GH Reference server to include a the '/genotypephenotype/search' endpoint.  This document describes the experience and makes some targeted suggestions for improvements, primarily for the request payload.

## Approach
We based our work on the model captured in [ga4gh/schemas commit of Jul 30, 2015](https://github.com/ga4gh/schemas/tree/be171b00a5f164836dfd40ea5ae75ea56924d316).  This version of the schema predates the [separated genotype to phenotype files from baseline](https://github.com/ga4gh/schemas/commit/846b711fdcf544bf889cc7dbab19c6c48e9a9428).

The code was based on a [branch](https://github.com/ga4gh/server/tree/g2p) setup for this purpose by the server team.
No major refactoring of the server was needed, additional code was added to ga4gh/backend.py,ga4gh/frontend.py and test/unit/test_views.py


## Data
The cancer genome database [Clinical Genomics Knowledge Base](http://nif-crawler.neuinfo.org/monarch/ttl/cgd.ttl) published by the Monarch project was the source of Evidence.   


![image](https://cloud.githubusercontent.com/assets/47808/9338065/a0a84b8e-4597-11e5-82ed-65d7b9f3ae97.png)


## API
The GA4GH schemas define a single endpoint `/genotypephenotype/search` which accepts a POST of a [request body](https://github.com/ga4gh/schemas/blob/be171b00a5f164836dfd40ea5ae75ea56924d316/src/main/resources/avro/genotypephenotypemethods.avdl#L102)  containing one or more of [Feature](https://github.com/ga4gh/schemas/blob/be171b00a5f164836dfd40ea5ae75ea56924d316/src/main/resources/avro/sequenceAnnotations.avdl#L105), [PhenotypeInstance](https://github.com/ga4gh/schemas/blob/be171b00a5f164836dfd40ea5ae75ea56924d316/src/main/resources/avro/genotypephenotype.avdl#L77), [EnvironmentalContext](https://github.com/ga4gh/schemas/blob/be171b00a5f164836dfd40ea5ae75ea56924d316/src/main/resources/avro/genotypephenotype.avdl#L49), and [Evidence](https://github.com/ga4gh/schemas/blob/be171b00a5f164836dfd40ea5ae75ea56924d316/src/main/resources/avro/genotypephenotype.avdl#L113) which are combined as a logical AND to query the underlying datastore.  Missing types are treated as a `wildcard` returning all data.  Responses of matching data are returned as a list of  [FeaturePhenotypeAssociation](https://github.com/ga4gh/schemas/blob/be171b00a5f164836dfd40ea5ae75ea56924d316/src/main/resources/avro/genotypephenotype.avdl#L132).  All types rely heavily on [OntologyTerm](https://github.com/ga4gh/schemas/blob/be171b00a5f164836dfd40ea5ae75ea56924d316/src/main/resources/avro/ontologies.avdl#L10)

### Request
![image](https://cloud.githubusercontent.com/assets/47808/9643362/4e081ae0-5176-11e5-8550-abd9c7c43d23.png)
http://yuml.me/edit/bf06b90a

### Response
![image](https://cloud.githubusercontent.com/assets/47808/9339152/53d42aca-459d-11e5-8c91-204f42dc233a.png)

http://yuml.me/edit/25343da1

----
## Implementation

![image](https://cloud.githubusercontent.com/assets/47808/9591417/18e1d2c0-4ff0-11e5-90b6-3d2d4f76d31e.png)

http://yuml.me/c97fada2


----
## Issues 

### Query by example

There are four datatypes types for each entity [string, external identifier, ontology identifier and 'entity'].
Currently the implementation handles queries of [string, external identifier and ontology identifier].  

The  'entity' query is a type of query-by-example has been deferred.  Challenges that arose: 

* schema constraints:  there are several fields within the schemas that are defined as non-null. This may be fine when creating an entity from a data store, however, they are problematic when creating an entity to be used in a query.

* additional discussions needed to determine what properties from an existing entity will be used for the query and which will be ignored.  For example [a Feature](https://github.com/ga4gh/schemas/blob/6725fb6653eb5642c0dc4884c82016db1c24c5c3/src/main/resources/avro/sequenceAnnotations.avdl#L105) has [id,parentIds, featureSetId, referenceName, start,end, strand, featureType, attributes]  we need to specify exactly what the query's expectations are.  

*Recommendation:* Leave the schema definitions as-is.  However, leave the entity query-by-example unimplemented.  Implement when demand exists with sufficient use case details.


### Ontology Queries

* The 'ontologySource' is assumed to be equivalent to an Ontologies 'prefix'.  However, no agreement or mechanism exists to align the ontologySource string to a specific URI.  

*Recommend:* collapsing ontologySource and identifier into a single field 'ontologyURI' 

### Name collision (SearchFeaturesResponse)

That schema contains two definitions of the class `[SearchFeaturesRequest,SearchFeaturesResponse]`.  These conflict in the generated code with other classes of the same name.

The schema project the current server is based on is  `version = '0.6.be171b00'`
Snippets from this commit follow

* One in the file genotypephenotypemethods.avdl,  protocol GenotypePhenotypeMethods
```
/** This is the response from `POST /genotypephenotype/search` expressed as JSON. */
record SearchFeaturesResponse {
  /**
  The list of matching FeaturePhenotypeAssociation.
  */
  array<org.ga4gh.models.FeaturePhenotypeAssociation> associations = [];

  ...
```

* The second one is found in sequenceAnnotationmethods.avdl 
```
  /** This is the response from `POST /features/search` expressed as JSON. */
  record SearchFeaturesResponse {
    /**
    The list of matching annotations, sorted by start position. Annotations which
    share a start position are returned in a deterministic order.
    */
    array<org.ga4gh.models.Feature> features = [];

    ... 
```

* The generated code only has the class associated with `sequenceAnnotationmethods.avdl`
 

Both sequenceAnnotationmethods.avdl and genotypephenotypemethods.avdl share the same namespace `@namespace("org.ga4gh.methods")` each file defines an enclosing `protocol`.

In the [names section of the spec](https://avro.apache.org/docs/1.7.7/spec.html#Names)

```
A name only is specified, i.e., a name that contains no dots. In this case the namespace is taken from the most tightly enclosing schema or protocol. For example, if "name": "X" is specified, and this occurs within a field of the record definition of org.foo.Y, then the fullname is org.foo.X. If there is no enclosing namespace then the null namespace is used.
```

The schemas pass validation.
```
A schema or protocol may not contain multiple definitions of a fullname. Further, a name must be defined before it is used ("before" in the depth-first, left-to-right traversal of the JSON parse tree, where the types attribute of a protocol is always deemed to come "before" the messages attribute.)
```

*Recommendation:*  Rename the GenotypePhenotypeMethods [SearchFeaturesRequest,SearchFeaturesResponse] to [SearchGenotypePhenotypeRequest,SearchGenotypePhenotypeResponse]

----
## TODO

### Pull Request Prep
```
General clean up.  Additional Tests.
```

### MS Literome adapter 
```
Create a facade to interact with MS:Literome.  See http://literome.azurewebsites.net 
```

### CIViC Client
```
angular UI and node reverse proxy
```

