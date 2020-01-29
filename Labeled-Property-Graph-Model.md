<p align="center">
  <img src="https://github.com/Brunovski/PhyloDB/blob/master/docs/data%20model/graph_model.png" width=70% height=70%>
</p>

***

Domain description:
* Taxon
  * Properties: 
    * id (_Unique_, _Mandatory_, _String_) - Taxonomic unit identifier.
    * description (_String_) - Taxonomic unit description.
  * Relations:
    * CONTAINS (To: Locus) - Expresses which loci compose this taxonomic unit.
* Locus
  * Properties: 
    * id (_Unique_, _Mandatory_, _String_) - Locus identifier.
    * description (_String_) - Locus description.
  * Relations:
    * CONTAINS (To: Allele) - Expresses which alleles compose this taxonomic unit.
* Allele
  * Properties: 
    * id (_Unique_, _Mandatory_, _String_) - Allele identifier.
    * description (_String_) - Allele description.
* Schema
  * Properties: 
    * id (_Unique_, _Mandatory_, _String_) - Schema identifier.
    * description (_String_) - Schema description.
    * tag (_String_) - Schema version.
  * Relations:
    * HAS (To: Locus) - Expresses which loci compose this schema.
      * Properties: 
        * part (_Mandatory_, _Integer_) - Expresses the order of the locus in the schema
  * Restrictions:
    * A schema must contain only loci of the same taxonomic unit.