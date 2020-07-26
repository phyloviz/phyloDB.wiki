**GET _/projects/{project}/datasets/{dataset}/isolates_**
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
  * **Content:** A list of objects with the resumed information of the isolates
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

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/projects/{project}/datasets{dataset}/isolates/{isolate}_**
----
**Description:** Retrieves the specified profile

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * isolate (_String_) Isolate identifier
  * **Query String:**
    * version (_Integer_, _Optional_) Version of the isolate information. Default value is the current version
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An object with the information of the isolate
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

**Error Responses:**
  * 404 Not Found
  * 401 Unauthorized

**Role:** _User_

**GET _/projects/{project}/datasets{dataset}/isolates/files_**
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

**PUT _/projects/{project}/datasets{dataset}/isolates/{isolate}_**
----
**Description:** Stores the specified isolate

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * isolate (_String_) Isolate identifier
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

**PUT _/projects/{project}/datasets{dataset}/isolates/files_**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
  * **Query String:**
    * id (_Integer_, _Optional_) Column of the file that contains the isolates identifier. Default value is 0
    * file (_File_, _Optional_) File that contains the isolates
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
  * **Example:**
```
?
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**POST _/projects/{project}/datasets{dataset}/isolates/files_**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
  * **Query String:**
    * id (_Integer_, _Optional_) Column of the file that contains the isolates identifier. Default value is 0
    * file (_File_, _Optional_) File that contains the isolates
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
  * **Example:**
```
?
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/projects/{project}/datasets{dataset}/isolates/{isolate}_**
----
**Description:** Deprecates the specified isolate

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * isolate (_String_) Isolate identifier
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_