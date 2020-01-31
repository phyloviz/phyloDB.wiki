**GET _/datasets_** <br />
----
**Description:** Obtain all public datasets.

**Request:**
  * **Query String:** page (_Optional_, _Integer_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A collection of datasets containing the respective ids, descriptions and names.
  * **Example:** `[{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "description": "description", "name": "dataset"}]`

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_

**GET _/datasets/{dataset}_** <br />
----
**Description:** Obtain a specific dataset.

**Request:**
  * **URI Params:** dataset (_UUID_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:** A dataset containing the respective id, description and name.
  * **Example:** `{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "description": "description", "name": "dataset"}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**GET _/datasets/{dataset}/schemas_** <br />
----
**Description:** Obtain the schema which the dataset follows.

**Request:**
  * **URI Params:** dataset (_UUID_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:** A schema containing the respective id, description.
  * **Example:** `{"id": "MLST", "description": "description"}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**POST _/datasets_** <br />
----
**Description:** Create a dataset.

**Request:**
  * **Content Type:** application/json
  * **Description:** A dataset containing the respective description and name. If it is a private dataset must include the project id.
  * **Example:** `{"description": "description", "name": "dataset", "project_id": "8f4d82c1-3533-4950-be54-858b60841eb5"}`

**Success Response:**
  * **Status Code:** 201 Created 
  * **Content Type:** application/json
  * **Description:** A dataset containing the respective id, description and name.
  * **Example:** `{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "description": "description", "name": "dataset"}`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**PUT _/datasets/{dataset}_** <br />
----
**Description:** Update a dataset.

**Request:**
  * **URI Params:** dataset (_UUID_)
  * **Content Type:** application/json
  * **Description:**  A dataset containing the respective id, description and name.
  * **Example:** `{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "description": "description", "name": "dataset"}`

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/datasets/{dataset}_** <br />
----
**Description:** Remove a dataset.

**Request:**
  * **URI Params:** dataset (_UUID_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_