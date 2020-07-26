**GET /projects/{project}/datasets/{dataset}/inferences/{inference}/visualizations**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * inference (_String_) Inference identifier
  * **Query String:**
    * page (_Integer_, _Optional_) Page to retrieve. Default value is 0
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** A list of objects with the resumed information of the visualizations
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

**GET /projects/{project}/datasets{dataset}/inferences/{inference}/visualizations/{visualization}**
----
**Description:** Retrieves the specified visualization

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * inference (_String_) Inference identifier
    * visualization (_String_) Visualization identifier
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An object with the information of the visualization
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

**DELETE /projects/{project}/datasets{dataset}/inferences/{inference}/visualizations/{visualization}**
----
**Description:** Deprecates the specified visualization

**Request:**
  * **URI Params:**
    * project (_String_) Project identifier
    * dataset (_String_) Dataset identifier
    * inference (_String_) Inference identifier
    * visualization (_String_) Visualization identifier
  * **Example:**
```
?
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_