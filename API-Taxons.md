**GET /taxons**
----
**Description:** Retrieves the specified page of taxons

**Request:**
  * **Query String:**
    * page (_Integer_, _Optional_) Page to retrieve. Default value is 0
  * **Example:** 
```
curl --location --request GET 'http://localhost:8080/taxons?provider=google'
--header 'Content: application/json'
--header 'Authorization: Bearer {Access Token}
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** A list of objects with the resumed information of the taxons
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
[{"id": "bbacilliformis", "version": 1}, {"id": "spneumoniae", "version": 2}]
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET /taxons/{taxon}**
----
**Description:** Retrieves the specified taxon

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
  * **Query String:**
    * version (_Integer_, _Optional_) Version of the taxon information. Default value is the current version
  * **Example:** 
```
curl --location --request GET 'http://localhost:8080/taxons/bbacilliformis?provider=google'
--header 'Content: application/json'
--header 'Authorization: Bearer {Access Token}
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An object with the information of the taxon
  * **Content Type:**
    * application/json
  * **Schema:** 
```
{
   "id": String
   "version": Integer
   "deprecated": Boolean
   "description": String
}
```
  * **Example:** 
```json
{
   "id": "8fdaea41-23ca-42cc-a3aa-063bb42bb842", 
   "version": 1,
   "deprecated": false,
   "description": "Example taxon"
}
```

**Error Responses:**
  * 404 Not Found
  * 401 Unauthorized

**Role:** _User_

**PUT /taxons/{taxon}**
----
**Description:** Stores the specified taxon

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
  * **Content:** An object with the information of the taxon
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
curl --location --request PUT 'http://localhost:8080/taxons/bbacilliformis?provider=google'
--header 'Content-Type: application/json'
--header 'Authorization: Bearer {Access Token} 
--data-raw {
   "id": "bbacilliformis",
   "description": "Example taxon"
}
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**DELETE /taxons/{taxon}**
----
**Description:** Deprecates the specified taxon

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
  * **Example:** 
```
curl --location --request DELETE 'http://localhost:8080/taxons/bbacilliformis?provider=google'
--header 'Authorization: Bearer {Access Token}
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 401 Unauthorized

**Role:** _Admin_
