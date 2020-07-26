**GET _/projects/{project}/datasets/{dataset}/inferences_**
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
  * **Content:** A list of objects with the resumed information of the inferences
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

**GET _/projects/{project}/datasets{dataset}/inferences/{inference}_**
----
**Description:** Retrieves the specified inference

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * inference (_String_) Inference identifier
  * **Query String:**
    * format (_String_, _Optional_) Format of the inference tree. Default value is newick
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An object with the information of the inference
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


**POST _/projects/{project}/datasets{dataset}/inferences_**
----
**Description:** Creates the specified inference

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
  * **Query String:**
    * format (_String_, _Optional_) Format of the inference tree
    * file (_File_, _Optional_) File that contains the inference tree
  * **Content:**  An object with an id to identify the created inference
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

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/projects/{project}/datasets{dataset}/inferences/{inference}_**
----
**Description:** Deprecates the specified inference

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * inference (_String_) Inference identifier
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_