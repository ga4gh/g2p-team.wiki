_On the July 9 G2P team call, the topic of a comparison of ClinGen to G2P data models was raised.  Notes from comparison follow_

## ClinGen

Background Information 

*  [ClinGen Home]( http://www.clinicalgenome.org/)
* [ClinVar and ClinGen](http://www.ncbi.nlm.nih.gov/clinvar/docs/clingen/)
*  [data-sharing](http://www.clinicalgenome.org/data-sharing/)
*  [data model (excel)](http://www.clinicalgenome.org/site/assets/files/1922/dbgapclingensubmissiontemplate_20nov2014.xlsx)

## Data Model notes

[GA4GH::Meta](https://github.com/ga4gh/schemas/blob/21d6575e165d01f24b69ebeaf3890bd4872f82c7/src/main/resources/avro/metadata.avdl) vs. [ClinGen::Cases(excel)](http://www.clinicalgenome.org/site/assets/files/1922/dbgapclingensubmissiontemplate_20nov2014.xlsx)

* ClinGen::Subject vs GA4GH::Subject
  * There are several differences:  
      * GA4GH captures phenotype, diseases,treatments.  ClinGen captures maternal/paternal ids, collection [1000 genomes,...] , kayotype

* ClinGen::Sample vs GA4GH::Sample
  * GA4GH is a superset, except for kayotype  

* ClinGen::Case vs GA4GH::[multiple]
  * ClinGen::Case is a "join table" between Sample and Subject.  Additional attributes include phenotypes, and conset, contact indicators  
  * GA4GH::Sample has an association with individual
  * 

* ClinGen::Experiment v.  GA4GH::Experiment
  * ClinGen has two typed fields: 
     * method_type [Sequencing,Oligo aCGH,SNP Array,BAC aCGH,Curated,Digital Array,FISH,Gene Expression Array,Karyotyping,MAPH,MassSpec,Merging,Multiple Complete Digestion,MLPA,Optical Mapping,PCR,qPCR (Real-time PCR),ROMA] 
     * analysis_type [Paired-end Mapping,Read Depth,One End Anchored Assembly,Split Read Mapping,Sequence Assembly (de novo or local),Sequence Alignment,Probe Signal Intensity,SNP Genotyping Analysis,MCD Analysis,Merging,Optical Mapping,Serial Analysis of Gene Expression,Manual Observation,Curated,Other]
  *  Otherwise, GA4GH is a superset of ClinGen

* ClinGen::VariantCalls  v. GA4GH::Call
  *  This is where the mapping gets interesting:
  *   ClinGen uses inner & outer start/stop coordinates,  GA4GH uses 'classic' mode where [referenceName,start,end, referenceBases,alternateBases] are used and a more recent implementation where [CallSet and VariantSet] identifiers are used.
  *   Identifiers.  Clinicians and Researchers tend to refer to Variants by their name.  There are multiple conventions describing these names.  ClinGen::VariantCalls does not refer to the names at all and GA4GH simply maintains it as an array of strings [Variant.names]  
     * Note: [CSN](http://biorxiv.org/content/early/2015/03/21/016808.1.full-text.pdf+html)
clinical	sequencing	nomenclature	(CSN), a fixed	variant	annotation	consistent with
the	principles	of	the	Human	Genome	Variation	Society	(HGVS) guidelines,
(this has not yet been accepted by GA4GH [312](https://github.com/ga4gh/schemas/issues/312) [333](https://github.com/ga4gh/schemas/issues/333) )



* Evidence: ClinGen maintains several clinical attributes  with the Variant Record [clinical_significance,	Assertion method,	Collection method,	Affected status].  GA4GH maintains Evidence  linked to Variant via the FeaturePhenotypeAssociation. GA4GH::Evidence is an OntologyTerm ( ECO or OBI is recommended)

* ClinicalTreatment: importantly, ClinGen does not have a well developed model for [drug, treatment]
  *  GA4GH::MetaData.Individual has a single string "clinicalTreatment"
  *  _Assumption_: FeaturePhenotypeAssociation is the correct place for drug ontologies http://www.ontobee.org/browser/index.php?o=DRON