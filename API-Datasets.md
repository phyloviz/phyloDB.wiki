**GET /projects/{project}/datasets**
----
**Description:** Retrieves the specified page of datasets

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
  * **Query String:**
    * page (_Integer_, _Optional_) Page to retrieve. Default value is 0
  * **Example:** 
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** A list of objects with the resumed information of the datasets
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

**GET /projects/{project}/datasets/{dataset}**
----
**Description:** Retrieves the specified dataset

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
  * **Query String:**
    * version (_Integer_, _Optional_) Version of the dataset information. Default value is the current version
  * **Example:** 
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An object with the information of the dataset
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

**PUT /projects/{project}/datasets/{dataset}**
----
**Description:** Updates the specified dataset

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
  * **Content:** An object with the dataset information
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

**POST /projects/{project}/datasets**
----
**Description:** Creates the specified project

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
  * **Content:** An object with the dataset information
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
  * **Status Code:** 201 Created
  * **Content:** An object with an id to identify the created dataset
  * **Content Type:**
    * application/json
  * **Example:** 
```json
{
   "id": "b0145762-abb8-438b-a8a7-5800a633668a"
}
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE /projects/{project}/datasets/{dataset}**
----
**Description:** Deprecates the specified dataset

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
  * **Example:** 
```
?
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_
