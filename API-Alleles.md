**GET /taxons/{taxon}/loci/{locus}/alleles**
----
**Description:** Retrieves the specified page of alleles

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * locus(_String_) Locus identifier
  * **Query String:**
    * page (_Integer_, _Optional_) Page to retrieve. Default value is 0
    * project (_String_, _Optional_) Project identifier. Default value is null
  * **Example:**
```
curl --location --request GET 'http://localhost:8080/taxons/bbacilliformis/loci/ftsZ/alleles?provider=google'
--header 'Content: application/json'
--header 'Authorization: Bearer {Access Token}
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** A list of objects with the resumed information of the alleles
  * **Content Type:**
    * application/json
  * **Schema:** 
```
[
   {
      "id": String
      "project_id": String (Optional)
      "version": Integer
   },
   ...
]
```
  * **Example:**
```json
[{"id": "1", "version": 1}, {"id": "2", "version": 2}]
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET /taxons/{taxon}/loci/{locus}/alleles/{allele}**
----
**Description:** Retrieves the specified allele

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * locus (_String_) Locus identifier
    * allele (_String_) Allele identifier
  * **Query String:**
    * version (_Integer_, _Optional_) Version of the allele information. Default value is the current version
    * project (_String_, _Optional_) Project identifier. Default value is null
  * **Example:**
```
curl --location --request GET 'http://localhost:8080/taxons/bbacilliformis/loci/ftsZ/alleles/1?provider=google'
--header 'Content: application/json'
--header 'Authorization: Bearer {Access Token}
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An object with the information of the allele
  * **Content Type:**
    * application/json
  * **Schema:** 
```
{
   "taxon_id": String
   "locus_id": String
   "id": String
   "project_id": String (Optional)
   "version": Integer
   "deprecated": Boolean
   "sequence": String
}
```
  * **Example:**
```json
{
   "taxon_id": "bbacilliformis",
   "locus_id": "ftsZ",
   "id": "1",
   "version": 1,
   "deprecated": false,
   "sequence": "TCGAGGAACCGCTCGAG"
}
```

**Error Responses:**
  * 404 Not Found
  * 401 Unauthorized

**Role:** _User_

**GET /taxons/{taxon}/loci/{locus}/alleles/files**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * locus(_String_) Locus identifier
  * **Query String:**
    * page (_Integer_, _Optional_) Page to retrieve. Default value is 0
    * project (_String_, _Optional_) Project identifier. Default value is null
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** ?
  * **Content Type:**
    * text/plain
  * **Example:**
```
?
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**PUT /taxons/{taxon}/loci/{locus}/alleles/{allele}**
----
**Description:** Stores the specified allele

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * locus(_String_) Locus identifier
    * allele (_String_) Allele identifier
  * **Content:** ?
  * **Content Type:**
    * application/json
  * **Schema:** 
```
?
```
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**PUT /taxons/{taxon}/loci/{locus}/alleles/files**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * locus(_String_) Locus identifier
  * **Query String:**
    * file (_File_) File that contains the alleles
  * **Content:** ?
  * **Content Type:**
    * multipart/form-data
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** ?
  * **Content Type:**
    * application/json
  * **Schema:** 
```
?
```
  * **Example:**
```json
?
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**POST /taxons/{taxon}/loci/{locus}/alleles/files**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * locus(_String_) Locus identifier
  * **Query String:**
    * file (_File_) File that contains the alleles
  * **Content:** ?
  * **Content Type:**
    * multipart/form-data
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** ?
  * **Content Type:**
    * application/json
  * **Schema:** 
```
?
```
  * **Example:**
```json
?
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE /taxons/{taxon}/loci/{locus}/alleles/{allele}**
----
**Description:** Deprecates the specified allele

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * locus(_String_) Locus identifier
    * allele (_String_) Allele identifier
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_