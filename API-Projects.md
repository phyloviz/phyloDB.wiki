**GET _/projects_** <br />
----
**Description:** Obtain all projects.

**Request:**
  * **Query String:** page (_Optional_, _Integer_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A collection of projects containing the respective ids, descriptions and names.
  * **Example:** `[{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "description": "description", "name": "project"}]`

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_

**GET _/projects/{project}_** <br />
----
**Description:** Obtain a specific project.

**Request:**
  * **URI Params:** project (_UUID_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:** A project containing the respective id, description and name.
  * **Example:** `{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "description": "description", "name": "project"}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**GET _/projects/{project}/users_** <br />
----
**Description:** Obtain the users participating in the project.

**Request:**
  * **URI Params:** project (_UUID_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:** A collection of users containing the respective ids.
  * **Example:** `{"id": "user1"}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**GET _/projects/{project}/datasets_** <br />
----
**Description:** Obtain the datasets within a project.

**Request:**
  * **URI Params:** project (_UUID_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:** A collection of datasets containing the respective ids, description and names.
  * **Example:** `{"id": "8f4d82c1-3500-4950-be54-858b60841eb5", "description": "description", "name": "dataset", "public": "false"}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**POST _/projects_** <br />
----
**Description:** Create a project.

**Request:**
  * **Content Type:** application/json
  * **Description:** A project containing the respective description and name.
  * **Example:** `{"description": "description", "name": "project"}`

**Success Response:**
  * **Status Code:** 201 Created 
  * **Content Type:** application/json
  * **Description:** A project containing the respective id, description and name.
  * **Example:** `{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "description": "description", "name": "project"}`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**PUT _/projects/{project}_** <br />
----
**Description:** Update a project.

**Request:**
  * **URI Params:** project (_UUID_)
  * **Content Type:** application/json
  * **Description:**  A project containing the respective id, description and name.
  * **Example:** `{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "description": "description", "name": "project"}`

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**PUT _/projects/{project}/users/{user}_** <br />
----
**Description:** Add user to project.

**Request:**
  * **URI Params:** 
    * project (_UUID_)
    * user (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/project/{project}_** <br />
----
**Description:** Remove a project.

**Request:**
  * **URI Params:** project (_UUID_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/project/{project}/users/{user}_** <br />
----
**Description:** Remove a user from a project.

**Request:**
  * **URI Params:** 
    * project (_UUID_)
    * user (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_