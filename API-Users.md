**GET _/users_** <br />
----
**Description:** Obtain all users.

**Request:**
  * **Query String:** page (_Optional_, _Integer_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A collection of users containing the respective ids.
  * **Example:** `[{"id": "user1"}]`

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_

**GET _/users/{user}_** <br />
----
**Description:** Obtain a user.

**Request:**
  * **URI Params:** user (_String_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A user containing the respective id, provider and type.
  * **Example:** `{"id": "user1", "provider": "google", "type": "admin"}`

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_

**PUT _/users/{user}_** <br />
----
**Description:** Update a user.

**Request:**
  * **URI Params:** user (_String_)
  * **Content Type:** application/json
  * **Description:** A user containing the respective id, provider and type.
  * **Example:** `{"id": "user1", "provider": "google", "type": "admin"}`

**Success Response:**
  * **Status Code:** 204 No Content`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**DELETE _/users/{user}_** <br />
----
**Description:** Remove a user.

**Request:**
  * **URI Params:** user (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_