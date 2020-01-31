**GET _/datasets/{dataset}/analyses_** <br />
----
**Description:** Obtain all analyses of a dataset.

**Request:**
  * **URI Params:** dataset (_UUID_)
  * **Query String:** page (_Optional_, _Integer_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A collection of analyses with their respective ids.
  * **Example:** `[{"id": "goeBURST"}]`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/datasets/{dataset}/analyses/{analysis}_** <br />
----
**Description:** Obtain a specific analysis.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * analysis (_String_)
  * **Query String:** format (_Optional_, _Integer_)
  * **Headers:**
    * **Accept:** application/json, application/octet-stream

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json, application/octet-stream
  * **Description:** An analysis with the respective id and graph.
  * **Example:** `{"id": "goeBURST", "graph": [{"id": "1", "to": "3", "weight": 5}]}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**PUT _/datasets/{dataset}/analyses/{analysis}_** <br />
----
**Description:** Create an analysis.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * analysis (_String_)
  * **Query String:** format (_Optional_, _Integer_)
  * **Content Type:** application/json, application/octet-stream
  * **Description:** An analysis with the respective id and graph.
  * **Example:** `{"id": "goeBURST", "graph": [{"id": "1", "to": "3", "weight": 5}]}`

**Success Response:**
  * **Status Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/datasets/{dataset}/analyses/{analysis}_** <br />
----
**Description:** Remove an analysis.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * analysis (_String_)

**Success Response:**
  * **Status Code:** 204 No Content 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_