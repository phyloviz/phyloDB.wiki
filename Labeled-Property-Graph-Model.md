# Graph Model
<p align="center">
  <img src="https://github.com/Brunovski/PhyloDB/blob/master/wiki/images/phylodb-datamodel.png">
</p>

This architecture follows the concepts presented in [Neo4j documentation](https://neo4j.com/developer/guide-data-modeling/)

***

# Domain description

## Taxon
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Taxonomic unit identifier.
  * deprecated (_Mandatory_, _Boolean_) - Deprecated flag.
* Relations:
  * CONTAINS (To: Locus) - Expresses which loci compose this taxonomic unit.
  * CONTAINS_DETAILS (To: TaxonDetails) - Expresses which are the properties, by version, of this taxonomic unit.
    * Properties: 
      * from (_Mandatory_, _Date_) - Expresses the date that this detail was created.
      * to (_Date_) - Expresses the date until this detail was the current version. If doesn't exist then its the current detail.
      * version (_Mandatory_, _Integer_) - Number of the version of this detail.

## TaxonDetails
* Properties: 
  * description (_String_) - Taxonomic unit description.

## Locus
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Locus identifier.
  * deprecated (_Mandatory_, _Boolean_) - Deprecated flag.
* Relations:
  * CONTAINS (To: Allele) - Expresses which alleles compose this taxonomic unit.
  * CONTAINS_DETAILS (To: LocusDetails) - Expresses which are the properties, by version, of this locus.
    * Properties: 
      * from (_Mandatory_, _Date_) - Expresses the date that this detail was created.
      * to (_Date_) - Expresses the date until this detail was the current version. If doesn't exist then its the current detail.
      * version (_Mandatory_, _Integer_) - Number of the version of this detail.

## LocusDetails
* Properties: 
  * description (_String_) - Locus description.

## Allele
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Allele identifier.
  * deprecated (_Mandatory_, _Boolean_) - Deprecated flag.
* Relations:
  * CONTAINS_DETAILS (To: AlleleDetails) - Expresses which are the properties, by version, of this allele.
    * Properties: 
      * from (_Mandatory_, _Date_) - Expresses the date that this detail was created.
      * to (_Date_) - Expresses the date until this detail was the current version. If doesn't exist then its the current detail.
      * version (_Mandatory_, _Integer_) - Number of the version of this detail.

## AlleleDetails
* Properties: 
  * sequence (_String_) - Allele sequence.

## Schema
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Schema identifier.
  * deprecated (_Mandatory_, _Boolean_) - Deprecated flag.
* Relations:
  * CONTAINS_DETAILS (To: SchemaDetails) - Expresses which are the properties, by version, of this schema.
    * Properties: 
      * from (_Mandatory_, _Date_) - Expresses the date that this detail was created.
      * to (_Date_) - Expresses the date until this detail was the current version. If doesn't exist then it's the current detail.
      * version (_Mandatory_, _Integer_) - Number of the version of this detail.
* Restrictions:
  * A schema must contain only loci of the same taxonomic unit.

## SchemaDetails
* Properties: 
  * description (_String_) - Schema description.
* Relations:
  * HAS (To: Locus) - Expresses which loci compose this schema.
    * Properties: 
      * part (_Mandatory_, _Integer_) - Expresses the order of the locus in the schema.
      * version (_Mandatory_, _Integer_) - Expresses the version of the loci that composes this schema.

## Dataset
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Dataset identifier.
  * deprecated (_Mandatory_, _Boolean_) - Deprecated flag.
* Relations:
  * CONTAINS (To: Profile) - Expresses which allelic profiles exist in this dataset.
  * CONTAINS (To: Isolate) - Expresses which isolates exist in this dataset.
* Restrictions:
  * A dataset must follow one schema.

## DatasetDetails
* Properties: 
  * name (_String_) - Dataset name.
* Relations:
  * HAS (To: Schema) - Expresses which is the schema that this dataset follows.
    * Properties: 
      * version (_Mandatory_, _Integer_) - Expresses the version of the schema that composes this dataset.

## Profile
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Allelic profile identifier.
  * deprecated (_Mandatory_, _Boolean_) - Deprecated flag.
* Relations:
  * HAS (To: Coordinate) - Expresses which coordinate this profile has for a given visualization graph.
  * DISTANCES (To: Profile) - Expresses the distance, inferred by an analysis, to another profile within a graph.
    * Properties: 
      * id(_Mandatory_, _String_) - Inference identifier
      * algorithm (_Mandatory_, _String_) - Algorithms used name.
      * weight (_Mandatory_, _Integer_) - Weight value.
      * deprecated (_Mandatory_, _Boolean_) - Deprecated flag.
      * fromVersion (_Mandatory_, _Integer_) - Version of from profile.
      * toVersion (_Mandatory_, _Integer_) - Version of to profile.
* Restrictions:
  * A profile can only have relationships with the alleles that belongs to the loci which composes the dataset that this profile belongs.
  * A profile can only have relationships with the alleles that are public or belong to the same project.

## ProfileDetails
* Properties: 
  * aka (_String_) - Allelic profile name.
* Relations:
  * HAS (To: Allele) - Expresses which alleles define this profile.
    * Properties: 
      * version (_Mandatory_, _Integer_) - Expresses the version of the allele that composes this profile.
      * part (_Mandatory_, _Integer_) - Part of the schema that this allele defines.
      * total (_Mandatory_, _Integer_) - Total of alleles needed to compose the schema for a profile.

## Isolate
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Isolate identifier.
  * deprecated (_Mandatory_, _Boolean_) - Deprecated flag.
* Restrictions:
  * An isolate can only have one profile.

## IsolateDetails
* Properties: 
  * description (_String_) - Isolate description.
* Relations:
  * HAS (To: Ancillary) - Expresses which ancillary details this isolate has.
  * HAS (To: Profile) - Expresses which allelic profiles this isolate has.
    * Properties: 
      * version (_Mandatory_, _Integer_) - Expresses the version of the profile that relates to this isolate.

## Ancillary
* Properties: 
  * key (_Mandatory_, _String_) - Ancillary detail key.
  * value (_Mandatory_, _String_) - Ancillary detail value.
* Restrictions:
  * The key and value attribute must be unique as a set.

## Coordinate
* Properties: 
  * visualization (_Mandatory_, _String_) - Visualization identifier.
  * analysis (_Mandatory_, _String_) - Analysis identifier.
  * x (_Mandatory_, _String_) - X axis value.
  * y (_Mandatory_, _String_) - Y axis value.
## Project
* Properties: 
  * id (_Unique_, _Mandatory_, _UUID_) - Project identifier.
  * description (_String_) - Project description.
  * name (_Mandatory_, _String_) - Project name.
* Relations:
  * CONTAINS (To: Allele) - Expresses which alleles this project has.
  * CONTAINS (To: Dataset) - Expresses which datasets this project has.
  * HAS (To: Dataset) - Expresses which public datasets have analysis related to this project.
## User
* Properties: 
  * id (_Unique_, _Mandatory_, _UUID_) - User identifier.
  * Provider (_Mandatory_, _String_) - User identity provider.
  * Type (_Mandatory_, _String_) - User type.
* Restrictions:
  * Type must be either user or admin.