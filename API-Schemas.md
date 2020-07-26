**GET /taxons/{taxon}/schemas**
----
**Description:** Retrieves the specified page of schemas

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
  * **Query String:**
    * page (_Integer_, _Optional_) Page to retrieve. Default value is 0
  * **Example:** 
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** A list of objects with the resumed information of the schemas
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

**GET /taxons/{taxon}/schemas/{schema}**
----
**Description:** Retrieves the specified schema

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * schema(_String_) Schema identifier
  * **Query String:**
    * version (_Integer_, _Optional_) Version of the schema information. Default value is the current version
  * **Example:** 
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An object with the information of the schema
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
  * 404 Not Found
  * 401 Unauthorized

**Role:** _User_

**PUT /taxons/{taxon}/schemas/{schema}**
----
**Description:** Stores the specified taxon

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * schema(_String_) Schema identifier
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

**Role:** _Admin_

**DELETE /taxons/{taxon}/schemas/{schema}**
----
**Description:** Deprecates the specified schema

**Request:**
  * **URI Params:**
    * taxon (_String_) Taxon identifier
    * schema(_String_) Schema identifier
  * **Example:** 
```
?
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 401 Unauthorized

**Role:** _Admin_