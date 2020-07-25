**GET _/users_**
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

**GET _/users/{user}_**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * user (_String_)
  * **Query String:**
    * provider (_String_)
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

**Role:** Any ?

**PUT _/users/{user}_**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * user (_String_)
  * **Query String:**
    * provider (_String_)
  * **Accept:**
    * ?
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

**DELETE _/users/{user}_**
----
**Description:** ?

**Request:**
  * **URI Params:**
    * user (_String_)
  * **Query String:**
    * provider (_String_)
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
