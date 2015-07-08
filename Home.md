Welcome to the g2p-team wiki!

## G2P Association Task Team Mission
The G2P Association Task Team is focused on standards for modeling, storing, and accessing associations between **genomic** and **phenotypic** features.  These may be the results of literature-curated data, analytical or machine-learning pipelines, EHR/patient-centered databases, etc. 

[Current implementations...](https://github.com/ga4gh/g2p-team/wiki/implementations)

## Association Types
While entitled the 'genotype to phenotype' team, we are concerned with modeling a variety of association data.  Currently in development are the following:
  * genotypic features (variant(s), genes, etc) that cause or influence phenotypic outcomes
  * drugs as a key player in responsiveness of diseases to therapies/treatments
  * pathogenicity calls

## Areas of Focus
  * **Data provenance** - any given association must provide a minimal amount of information to track the 'who' and 'why'.  For example, publication, database, study, workflow.
  * **Evidence** - related to provenance, this may include SOPs, assay results, machine learning studies, etc.
  * **Association Quality/Confidence** - data providers may include their own confidence level of a given association based on their own evidence model.  We should be able in share this kind of information.
  * **Association subjects** - requirements for Individuals (people), Populations, Samples (individuals, tissues, pooled or single-source), variants/haplotypes/partial-or-full-genotypes
  * Recommendations for **controlled vocabularies and ontologies** - develop a suggested set of ontologies to recommend data providers and consumers to utilize and standarize their data for use in Association statements.
  * **Environment** - how to represent and standardize environment, both for patients and derivative samples.

## Important Links
* G2P Avro code: [[genotypephenotype.avdl](https://github.com/ga4gh/schemas/blob/master/src/main/resources/avro/genotypephenotype.avdl)] [[genotypephenotypemethods.avdl](https://github.com/ga4gh/schemas/blob/master/src/main/resources/avro/genotypephenotypemethods.avdl)]
* Production [schemas]([genotypephenotype.avdl](https://github.com/ga4gh/schemas/)
* GA4GH [Data Working Group](http://ga4gh.org/#/) and [Global Alliance](http://genomicsandhealth.org/)