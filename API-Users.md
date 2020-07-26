**GET _/users_**
----
**Description:** Retrieves the specified page of Users

**Request:**
  * **Query String:**
    * page (_Integer_, _Optional_) Page to retrieve. Default value is 0
  * **Example:** 
```
curl --location --request GET 'http://localhost:8080/users?provider=google'
--header 'Content: application/json'
--header 'Authorization: Bearer {Access Token}
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** A list of objects with the resumed information of the users
  * **Content Type:**
    * application/json
  * **Example:** 
```
[{"email": "example1@gmail.com", "provider": "google", "version": 1}, {"email": "example2@gmail.com", "provider": "google", "version": 2}, ...]
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/users/{user}_**
----
**Description:** Retrieves the specified user

**Request:**
  * **URI Params:**
    * user (_String_) User email
  * **Query String:**
    * provider (_String_) Provider which the user registered with
    * version (_Integer_, _Optional_) Version of the user information. Default value is the current version
  * **Example:** 
```
curl --location --request GET 'http://localhost:8080/users/example1@gmail.com?provider=google'
--header 'Content: application/json'
--header 'Authorization: Bearer {Access Token}
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An object with the information of the user
  * **Content Type:**
    * application/json
  * **Example:** 
```
{
   "email": "example1@gmail.com", 
   "provider": "google", 
   "version": 1,
   "deprecated": false,
   "role": user
}
```

**Error Responses:**
  * 404 Not Found
  * 401 Unauthorized

**Role:** _User_

**PUT _/users/{user}_**
----
**Description:** Stores the specified user

**Request:**
  * **URI Params:**
    * user (_String_) User email
  * **Query String:**
    * provider (_String_) Provider which the user registered with
  * **Example:** 
```
curl --location --request PUT 'http://localhost:8080/users/example1@gmail.com?provider=google'
--header 'Content: application/json'
--header 'Content-Type: application/json'
--header 'Authorization: Bearer {Access Token} 
--data-raw '{
   "email": "example1@gmail.com", 
   "provider": "google", 
   "role": user
}'
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**DELETE _/users/{user}_**
----
**Description:** Deprecates the specified user

**Request:**
  * **URI Params:**
    * user (_String_) User email
  * **Query String:**
    * provider (_String_) Provider which the user registered with
  * **Example:** 
```
curl --location --request DELETE 'http://localhost:8080/users/example1@gmail.com?provider=google
--header 'Content: application/json'
--header 'Authorization: Bearer {Access Token}
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_
