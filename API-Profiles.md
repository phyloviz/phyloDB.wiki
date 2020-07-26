**GET /projects/{project}/datasets/{dataset}/profiles**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
  * **Query String:**
    * page (_Integer_, _Optional_) Page to retrieve. Default value is 0
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** A list of objects with the resumed information of the profiles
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

**GET /projects/{project}/datasets{dataset}/profiles/{profile}**
----
**Description:** Retrieves the specified profile

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * profile (_String_) Profile identifier
  * **Query String:**
    * version (_Integer_, _Optional_) Version of the profile information. Default value is the current version
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An object with the information of the profile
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

**GET /projects/{project}/datasets{dataset}/profiles/files**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
  * **Query String:**
    * page (_Integer_, _Optional_) Page to retrieve. Default value is 0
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

**PUT /projects/{project}/datasets{dataset}/profiles/{profile}**
----
**Description:** Stores the specified profile

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * profile (_String_) Profile identifier
  * **Query String:**
    * private_alleles (_Boolean_, _Optional_) Indicates if the alleles are private. Default value is false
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

**PUT /projects/{project}/datasets{dataset}/profiles/files**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
  * **Query String:**
    * private_alleles (_Boolean_, _Optional_) Indicates if the alleles are private. Default value is false
    * file (_File_) File that contains the profiles
  * **Content:** ?
  * **Content Type:**
    * multipart/form-data
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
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

**POST /projects/{project}/datasets{dataset}/profiles/files**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
  * **Query String:**
    * private_alleles (_Boolean_, _Optional_) Indicates if the alleles are private. Default value is false
    * file (_File_) File that contains the profiles
  * **Content:** ?
  * **Content Type:**
    * multipart/form-data
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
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

**DELETE /projects/{project}/datasets{dataset}/profiles/{profile}**
----
**Description:** Deprecates the specified profile

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * profile (_String_) Profile identifier
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_