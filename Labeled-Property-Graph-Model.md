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
  * description (_String_) - Taxonomic unit description.
* Relations:
  * CONTAINS (To: Locus) - Expresses which loci compose this taxonomic unit.
## Locus
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Locus identifier.
  * description (_String_) - Locus description.
* Relations:
  * CONTAINS (To: Allele) - Expresses which alleles compose this taxonomic unit.
## Allele
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Allele identifier.
  * sequence (_String_) - Allele sequence.
## Schema
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Schema identifier.
  * description (_String_) - Schema description.
* Relations:
  * HAS (To: Locus) - Expresses which loci compose this schema.
    * Properties: 
      * part (_Mandatory_, _Integer_) - Expresses the order of the locus in the schema
* Restrictions:
  * A schema must contain only loci of the same taxonomic unit.
## Dataset
* Properties: 
  * id (_Unique_, _Mandatory_, _UUID_) - Dataset identifier.
  * name (_String_) - Dataset name.
* Relations:
  * HAS (To: Schema) - Expresses which schema this dataset follows.
  * CONTAINS (To: Profile) - Expresses which allelic profiles exist in this dataset.
  * CONTAINS (To: Isolate) - Expresses which isolates exist in this dataset.
* Restrictions:
  * A dataset must follow one schema.
## Profile
* Properties: 
  * id (_Unique_, _Mandatory_, _UUID_) - Allelic profile identifier.
  * aka (_String_) - Allelic profile name.
* Relations:
  * HAS (To: Allele) - Expresses which alleles define this profile.
  * HAS (To: Coordinate) - Expresses which coordinate this profile has for a given visualization graph.
  * DISTANCES (To: Profile) - Expresses the distance, inferred by an analysis, to another profile within a graph.
    * Properties: 
      * project_id (_Mandatory_, _UUID_) - Project which this analysis was conducted (only mandatory if the analysis was made in a public dataset).
      * analysis (_Mandatory_, _String_) - Analysis identifier.
      * weight (_Mandatory_, _Integer_) - Weight value.
      * consistent (_Mandatory_, _Boolean_) - State of the analysis (only mandatory if the analysis was made in a public dataset).
* Restrictions:
  * A profile can only have relationships with the alleles that belongs to the loci which composes the dataset that this profile belongs.
  * A profile can only have relationships with the alleles that are public or belong to the same project.
  * The consistent property must be updated when an admin tempers with the data related to the public dataset.
## Isolate
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Isolate identifier.
  * description (_String_) - Isolate description.
* Relations:
  * HAS (To: Ancillary) - Expresses which ancillary details this isolate has.
  * HAS (To: Profile) - Expresses which allelic profiles this isolate has.
* Restrictions:
  * An isolate can only have one profile.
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