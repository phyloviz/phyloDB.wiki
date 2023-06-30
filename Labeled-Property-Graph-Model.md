# Graph Model

phyloDB rely on a graph data model which is represented in next Figure. This
model is built from a subset of the concepts and properties defined in the
TypOn ontology [1, 2], allowing the representation of the main entities in
phylogenetic analyses as well as their relationships. Other entities such as
users and projects are introduced to support user and project management,
including authorization and data versioning.

<p align="center">
  <img src="https://github.com/phyloviz/PhyloDB/blob/master/wiki/images/phylodb-datamodel.png">
</p>

***

# Domain description

The main concepts found in phylogenetic data are loci (group of [Locus](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#locus)), [Allele](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#allele), typing [Schema](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#schema), allelic [Profile](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#profile) and [Isolate](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#isolate). 
A [Taxon](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#taxon) or taxonomic unit has several associated loci, represented in the data model as depicted in the previous Figure by the relationship 'CONTAINS' between concepts Taxon and Locus.
Moreover, the fact that a locus denotes a region where alleles occur is represented by the relationship 'CONTAINS' between concepts 'Locus' and 'Allele'.  

Typing schemas can rely on several loci to characterise different allelic profiles, and this is expressed in the data model by the relationship 'HAS' between Schema Details and Locus.
Allelic profiles belong to a specific dataset as described by the relationship 'CONTAINS' between [Dataset](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#dataset) and Profile.
These profiles follow the same schema, therefore they should be related to the typing method used, and hence the 'HAS' relationship between  Dataset  and Schema. 

An isolate can be associated with typing information and a set of Ancillary details.
[Ancillary](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#ancillary) data include information about the place where the microorganism was isolated, the environment, the host, and other possible contextual details.
In the data model this is expressed with the relationship 'HAS' between Isolate Details and 'Ancillary'.
In practice the information about a given isolate has several ancillary data associated.
Since an isolate may be associated to an allelic profile, there is also a relationship 'HAS' between Isolate Details and Profile.

Other entities such as [User](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#user), [Project](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#project),  [UserDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#userdetails), [ProjectDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#projectdetails) are introduced to support user and project management, including authorization and data versioning.

The data model also supports versioning and soft deletion.
Given the data dependencies, the importance of keeping track of changes and for the sake of reproducible results, we avoid deleting information in the database.
In this case, by considering a versioning and a soft-delete strategy, information removal is possible while keeping previous results valid for the underlying version of the data. 
The versioning strategy to achieve this behavior is to separate each object from its state, link them through a relationship with the respective version number, and capture changes by having different state nodes. 
As depicted in the Figure, in the data model the name of the status nodes ends with **Details**, and the version annotations are done via relationship 'CONTAINS_DETAILS'. For this purpose, it exists [TaxonDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#taxondetails), [LocusDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#locusdetails), [AlleleDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#alleledetails), [SchemaDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#schemadetails), [ProfileDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#profiledetails), [IsolateDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#isolatedetails), [DatasetDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#datasetdetails), [UserDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#userdetails) and [ProjectDetails](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#projectdetails). 


The [Coordinate](https://github.com/phyloviz/PhyloDB/wiki/Labeled-Property-Graph-Model#coordinate) concept is to describe the  coordinates for a given visualization [algorithm](https://github.com/phyloviz/phyloDB/wiki/Algorithms).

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
  * type (_Unique_, _Mandatory_, _String_) - Schema type.
  * deprecated (_Mandatory_, _Boolean_) - Deprecated flag.
* Relations:
  * CONTAINS_DETAILS (To: SchemaDetails) - Expresses which are the properties, by version, of this schema.
    * Properties: 
      * from (_Mandatory_, _Date_) - Expresses the date that this detail was created.
      * to (_Date_) - Expresses the date until this detail was the current version. If doesn't exist then it's the current detail.
      * version (_Mandatory_, _Integer_) - Number of the version of this detail.
* Restrictions:
  * A schema must contain only loci of the same taxonomic unit.
  * Type must be 'mlst', 'mlva' or 'snp'.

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
  * CONTAINS_DETAILS (To: DatasetDetails) - Expresses which are the properties, by version, of this dataset.
    * Properties: 
      * from (_Mandatory_, _Date_) - Expresses the date that this detail was created.
      * to (_Date_) - Expresses the date until this detail was the current version. If doesn't exist then it's the current detail.
      * version (_Mandatory_, _Integer_) - Number of the version of this detail.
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
  * CONTAINS_DETAILS (To: ProfileDetails) - Expresses which are the properties, by version, of this profile.
    * Properties: 
      * from (_Mandatory_, _Date_) - Expresses the date that this detail was created.
      * to (_Date_) - Expresses the date until this detail was the current version. If doesn't exist then it's the current detail.
      * version (_Mandatory_, _Integer_) - Number of the version of this detail.
  * HAS (To: Coordinate) - Expresses which coordinate this profile has for a given visualization graph.
    * Properties: 
      * inferenceId(_Mandatory_, _String_) - Inference identifier
      * id(_Mandatory_, _String_) - Visualization identifier
      * algorithm (_Mandatory_, _String_) - Algorithms used name.
      * component(_Mandatory_, _Integer_) - Visualization component group.
      * deprecated (_Mandatory_, _Boolean_) - Deprecated flag.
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
* Relations:
  * CONTAINS_DETAILS (To: IsolateDetails) - Expresses which are the properties, by version, of this isolate.
    * Properties: 
      * from (_Mandatory_, _Date_) - Expresses the date that this detail was created.
      * to (_Date_) - Expresses the date until this detail was the current version. If doesn't exist then it's the current detail.
      * version (_Mandatory_, _Integer_) - Number of the version of this detail.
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
  * x (_Mandatory_, _String_) - X axis value.
  * y (_Mandatory_, _String_) - Y axis value.

## Project
* Properties: 
  * id (_Unique_, _Mandatory_, _String_) - Project identifier.
* Relations:
  * CONTAINS_DETAILS (To: ProjectDetails) - Expresses which are the properties, by version, of this project.
    * Properties: 
      * from (_Mandatory_, _Date_) - Expresses the date that this detail was created.
      * to (_Date_) - Expresses the date until this detail was the current version. If doesn't exist then it's the current detail.
      * version (_Mandatory_, _Integer_) - Number of the version of this detail.
  * CONTAINS (To: Allele) - Expresses which alleles this project has.
  * CONTAINS (To: Dataset) - Expresses which datasets this project has.

## ProjectDetails
* Properties: 
  * description (_String_) - Project description.
  * type (_Mandatory_, _String_) - Project type.
  * name (_Mandatory_, _String_) - Project name.
* Relations:
  * HAS (To: User) - Expresses which users have access to this project.
* Restrictions:
  * Type must be 'public' or 'private'.

## User
* Properties: 
  * id (_Unique_, _Mandatory_, _UUID_) - User identifier.
  * Provider (_Mandatory_, _String_) - User identity provider.
* Relations:
  * CONTAINS_DETAILS (To: UserDetails) - Expresses which are the properties, by version, of this user.
    * Properties: 
      * from (_Mandatory_, _Date_) - Expresses the date that this detail was created.
      * to (_Date_) - Expresses the date until this detail was the current version. If doesn't exist then it's the current detail.
      * version (_Mandatory_, _Integer_) - Number of the version of this detail.

## UserDetails
* Properties: 
  * role (_String_) - User role.
* Restrictions:
  * role must be either 'user' or 'admin'.

[1]  J. Almeida, J. Tiple, M. Ramirez, J. Melo-Cristino, C. Vaz, A. P. Francisco, J. A. Carriço, An Ontology
and a REST API for Sequence Based Microbial Typing Data, in: A. T. Freitas, A. Navarro (Eds.),
Bioinformatics for Personalized Medicine, Springer Berlin Heidelberg, Berlin, Heidelberg, 2012, pp. 21–
28.
[2] C. Vaz, A. P. Francisco, M. Silva, K. A. Jolley, J. E. Bray, H. Pouseele, J. Rothganger, M. Ramirez,
J. A. Carriço, Typon: the microbial typing ontology, Journal of Biomedical Semantics 5 (1) (2014) 43.
doi:10.1186/2041-1480-5-43.
