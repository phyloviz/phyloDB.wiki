**GET /taxons/{taxon}/loci**
----
**Description:** Retrieves the specified page of loci

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
  * **Query String:**
    * page (_Integer_, _Optional_) Page to retrieve. Default value is 0
  * **Example:**
```
curl --location --request GET 'http://localhost:8080/taxons/bbacilliformis/loci?provider=google'
--header 'Content: application/json'
--header 'Authorization: Bearer {Access Token}'
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** A list of objects with the resumed information of the loci
  * **Content Type:**
    * application/json
  * **Schema:** 
```
[
   {
      "id": String
      "version": Integer
   },
   ...
]
```
  * **Example:**
```json
[{"id": "ftsZ", "version": 1}, {"id": "flaA", "version": 2}]
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET /taxons/{taxon}/loci/{locus}**
----
**Description:** Retrieves the specified locus

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * locus (_String_) Locus identifier
  * **Query String:**
    * version (_Integer_, _Optional_) Version of the locus information. Default value is the current version
  * **Example:**
```
curl --location --request GET 'http://localhost:8080/taxons/bbacilliformis/loci/ftsZ?provider=google'
--header 'Content: application/json'
--header 'Authorization: Bearer {Access Token}'
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An object with the information of the locus
  * **Content Type:**
    * application/json
  * **Schema:** 
```
{
   "taxon_id": String
   "id": String
   "version": Integer
   "deprecated": Boolean
   "description": String
}
```
  * **Example:**
```json
{
   "taxon_id": "bbacilliformis",
   "id": "ftsZ", 
   "version": 1,
   "deprecated": false,
   "description": "Example locus"
}
```

**Error Responses:**
  * 404 Not Found
  * 401 Unauthorized

**Role:** _User_

**PUT /taxons/{taxon}/loci/{locus}**
----
**Description:** Stores the specified locus

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * locus (_String_) Locus identifier
  * **Content:** An object with the information of the locus
  * **Content Type:**
    * application/json
  * **Schema:** 
```
{
   "id": String
   "description": String
}
```
  * **Example:**
```
curl --location --request PUT 'http://localhost:8080/taxons/bbacilliformis/loci/ftsZ?provider=google'
--header 'Content-Type: application/json'
--header 'Authorization: Bearer {Access Token}'
--data-raw '{
   "id": "ftsZ",
   "description": "Example locus"
}'
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**DELETE /taxons/{taxon}/loci/{locus}**
----
**Description:** Deprecates the specified locus

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * locus (_String_) Locus identifier
  * **Example:**
```
curl --location --request DELETE 'http://localhost:8080/taxons/bbacilliformis/loci/ftsZ?provider=google'
--header 'Authorization: Bearer {Access Token}'
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 401 Unauthorized

**Role:** _Admin_
