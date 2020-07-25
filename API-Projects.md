**GET _/projects_**
----
**Description:** ?

**Request:**
  * **Query String:**
    * page (_Integer_, _Optional_)
  * **Example:** 
```
?
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** ?
  * **Content Type:**
    * application/json
  * **Example:** 
```
?
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** Any ?

**GET _/projects/{project}_**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * project (_String_)
  * **Query String:**
    * version (_Long_, _Optional_)
  * **Example:** 
```
?
```

**Success Response:**
  * **Status Code:** 200 OK ?
  * **Content:** ?
  * **Content Type:**
    * application/json
  * **Example:** 
```
?
```

**Error Responses:**
  * 404 Not Found
  * 401 Unauthorized

**Role:** _User_

**POST _/projects_**
----
**Description:** ?

**Request:**
  * **Accept:**
    * ?
  * **Example:** 
```
?
```

**Success Response:**
  * **Status Code:** 201 Created
  * **Content:** ?
  * **Content Type:**
    * ?
  * **Example:** 
```
?
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** Any ?

**PUT _/projects/{project}_**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * project (_String_)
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

**DELETE _/projects/{project}_**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * project (_String_)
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
