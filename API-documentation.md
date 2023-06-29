The phyloDB framework provides a secured API for phylogenetic data management on top of the Neo4j graph database, and the foundation to
deploy and run different inference and visualization optimizing algorithms over the data.

| Endpoints      | HTTP Methods |
| ----------- | ----------- |
| /users	      | [GET](https://github.com/phyloviz/phyloDB/wiki/API-Users#get-users)       |
| /users/{user}	   | [GET](https://github.com/phyloviz/phyloDB/wiki/API-Users#get-usersuser), [PUT](https://github.com/phyloviz/phyloDB/wiki/API-Users#put-usersuser), [DELETE](https://github.com/phyloviz/phyloDB/wiki/API-Users#delete-usersuser)      |
|/projects | [GET](https://github.com/phyloviz/phyloDB/wiki/API-Projects#get-projects), [POST](https://github.com/phyloviz/phyloDB/wiki/API-Projects#post-projects) |
|/projects/{project} |	[GET](https://github.com/phyloviz/phyloDB/wiki/API-Projects#get-projectsproject), [PUT](https://github.com/phyloviz/phyloDB/wiki/API-Projects#put-projectsproject), [DELETE](https://github.com/phyloviz/phyloDB/wiki/API-Projects#delete-projectsproject) |
|/projects/{project}/datasets | [GET](https://github.com/phyloviz/phyloDB/wiki/API-Datasets#get-projectsprojectdatasets), [POST](https://github.com/phyloviz/phyloDB/wiki/API-Datasets#post-projectsprojectdatasets) |
|/projects/{project}/datasets/{dataset} | [GET](https://github.com/phyloviz/phyloDB/wiki/API-Datasets#get-projectsprojectdatasetsdataset), [PUT](https://github.com/phyloviz/phyloDB/wiki/API-Datasets#put-projectsprojectdatasetsdataset), [DELETE](https://github.com/phyloviz/phyloDB/wiki/API-Datasets#delete-projectsprojectdatasetsdataset)|
|/projects/{project}/datasets/{dataset}/profiles | [GET](https://github.com/phyloviz/phyloDB/wiki/API-Profiles) |
|/projects/{project}/datasets/{dataset}/profiles/{profile} | [GET](https://github.com/phyloviz/phyloDB/wiki/API-Profiles#get-projectsprojectdatasetsdatasetprofilesprofile), [PUT](https://github.com/phyloviz/phyloDB/wiki/API-Profiles#put-projectsprojectdatasetsdatasetprofilesprofile), [DELETE](https://github.com/phyloviz/phyloDB/wiki/API-Profiles#delete-projectsprojectdatasetsdatasetprofilesprofile) |
|/projects/{project}/datasets/{dataset}/profiles/files |	[GET](https://github.com/phyloviz/phyloDB/wiki/API-Profiles#get-projectsprojectdatasetsdatasetprofilesfiles), [PUT](https://github.com/phyloviz/phyloDB/wiki/API-Profiles#put-projectsprojectdatasetsdatasetprofilesfiles), [POST](https://github.com/phyloviz/phyloDB/wiki/API-Profiles#post-projectsprojectdatasetsdatasetprofilesfiles) |
|/projects/{project}/datasets/{dataset}/isolates |	[GET](https://github.com/phyloviz/phyloDB/wiki/API-Isolates#get-projectsprojectdatasetsdatasetisolates) |
|/projects/{project}/datasets/{dataset}/isolates/{isolate} |	[GET](https://github.com/phyloviz/phyloDB/wiki/API-Isolates#get-projectsprojectdatasetsdatasetisolatesisolate), [PUT](https://github.com/phyloviz/phyloDB/wiki/API-Isolates#put-projectsprojectdatasetsdatasetisolatesisolate), [DELETE](https://github.com/phyloviz/phyloDB/wiki/API-Isolates#delete-projectsprojectdatasetsdatasetisolatesisolate)|
|/projects/{project}/datasets/{dataset}/isolates/files	| [GET](https://github.com/phyloviz/phyloDB/wiki/API-Isolates#get-projectsprojectdatasetsdatasetisolatesfiles), [PUT](https://github.com/phyloviz/phyloDB/wiki/API-Isolates#put-projectsprojectdatasetsdatasetisolatesfiles), [POST](https://github.com/phyloviz/phyloDB/wiki/API-Isolates#post-projectsprojectdatasetsdatasetisolatesfiles) |
|/projects/{project}/datasets/{dataset}/inferences	| [GET](https://github.com/phyloviz/phyloDB/wiki/API-Inferences#get-projectsprojectdatasetsdatasetinferences), [POST](https://github.com/phyloviz/phyloDB/wiki/API-Inferences#post-projectsprojectdatasetsdatasetinferences) |
|/projects/{project}/datasets/{dataset}/inferences/{inference}	|  [GET](https://github.com/phyloviz/phyloDB/wiki/API-Inferences#get-projectsprojectdatasetsdatasetinferencesinference), [DELETE](https://github.com/phyloviz/phyloDB/wiki/API-Inferences#delete-projectsprojectdatasetsdatasetinferencesinference) |
|/projects/{project}/datasets/{dataset}/inferences/{inference}/visualizations	|	[GET](https://github.com/phyloviz/phyloDB/wiki/API-Visualizations#get-projectsprojectdatasetsdatasetinferencesinferencevisualizations) |
|/projects/{project}/datasets/{dataset}/inferences/{inference}/visualizations/{visualization}  |  [GET](https://github.com/phyloviz/phyloDB/wiki/API-Visualizations#get-projectsprojectdatasetsdatasetinferencesinferencevisualizationsvisualization), [DELETE](https://github.com/phyloviz/phyloDB/wiki/API-Visualizations#delete-projectsprojectdatasetsdatasetinferencesinferencevisualizationsvisualization) |
|/projects/{project}/jobs |			[GET](https://github.com/phyloviz/phyloDB/wiki/API-Jobs#get-projectsprojectjobs), [POST](https://github.com/phyloviz/phyloDB/wiki/API-Jobs#post-projectsprojectjobs) |
|/projects/{project}/jobs/{job}		| [DELETE](https://github.com/phyloviz/phyloDB/wiki/API-Jobs#delete-projectsprojectjobsjob) |
|/taxa	| [GET](https://github.com/phyloviz/phyloDB/wiki/API-Taxa#get-taxa) |
|/taxa/{taxon}	 | [GET](https://github.com/phyloviz/phyloDB/wiki/API-Taxa#get-taxataxon), [PUT](https://github.com/phyloviz/phyloDB/wiki/API-Taxa#put-taxataxon), [DELETE](https://github.com/phyloviz/phyloDB/wiki/API-Taxa#delete-taxataxon) |
|/taxa/{taxon}/loci	|	[GET](https://github.com/phyloviz/phyloDB/wiki/API-Locus#get-taxataxonloci) |
|/taxa/{taxon}/loci/{locus} | [GET](https://github.com/phyloviz/phyloDB/wiki/API-Locus#get-taxataxonlocilocus), [PUT](https://github.com/phyloviz/phyloDB/wiki/API-Locus#put-taxataxonlocilocus), [DELETE](https://github.com/phyloviz/phyloDB/wiki/API-Locus#delete-taxataxonlocilocus) |
|/taxa/{taxon}/loci/{locus}/alleles |		[GET](https://github.com/phyloviz/phyloDB/wiki/API-Alleles#get-taxataxonlocilocusalleles)|
|/taxa/{taxon}/loci/{locus}/alleles/{allele}	| GET, PUT, DELETE |
|/taxa/{taxon}/loci/{locus}/alleles/files |	GET, PUT, POST |
|/taxa/{taxon}/schemas	|	GET|
|/taxa/{taxon}/schemas/{schema}	 | GET, PUT, DELETE|
