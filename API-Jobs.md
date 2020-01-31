**GET _/jobs_** <br />
----
**Description:** Obtain all jobs.

**Request:**
  * **Query String:** page (_Optional_, _Integer_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A collection of jobs containing the respective ids, datasets and algorithms.
  * **Example:** `[{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "dataset": "8f4d82c1-3333-4950-be54-858b60841eb5", "analysis": "goeBURST"}]`

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_

**GET _/jobs/{job}_** <br />
----
**Description:** Obtain a job.

**Request:**
  * **URI Params:** job (_UUID_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A job containing the respective id, dataset and algorithm.
  * **Example:** `{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "dataset": "8f4d82c1-3333-4950-be54-858b60841eb5", "analysis": "goeBURST"}`

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_

**POST _/jobs_** <br />
----
**Description:** Create a job.

**Request:**
  * **Content Type:** application/json
  * **Description:** A job containing the respective dataset and algorithm.
  * **Example:** `{"dataset": "8f4d82c1-3333-4950-be54-858b60841eb5", "analysis": "goeBURST"}`

**Success Response:**
  * **Status Code:** 201 Created 
  * **Content Type:** application/json
  * **Description:** A job containing the respective id, dataset and algorithm.
  * **Example:** `{"id": "8f4d82c1-3572-4950-be54-858b60841eb5", "dataset": "8f4d82c1-3333-4950-be54-858b60841eb5", "analysis": "goeBURST"}`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/jobs/{job}_** <br />
----
**Description:** Remove a job.

**Request:**
  * **URI Params:** job (_UUID_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_