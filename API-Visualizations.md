**GET _/datasets/{dataset}/analyses/{analysis}/visualizations_** <br />
----
**Description:** Obtain all visualizations of a dataset.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * analysis (_String_)
  * **Query String:** page (_Optional_, _Integer_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A collection of visualizations with their respective ids.
  * **Example:** `[{"id": "Forced-Directed Layout"}]`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/datasets/{dataset}/analyses/{analysis}/visualizations/{visualization}_** <br />
----
**Description:** Obtain a specific visualization.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * analysis (_String_)
    * visualization (_String_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json, application/octet-stream
  * **Description:** An visualization with the respective id and coordinates.
  * **Example:** `{"id": "Forced-Directed Layout", "graph": [{"id": "1", "x": "3", "y": 5}]}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**PUT _/datasets/{dataset}/analyses/{analysis}/visualizations/{visualization}_** <br />
----
**Description:** Create an visualization.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * analysis (_String_)
    * visualization (_String_)
  * **Content Type:** application/json
  * **Description:** An visualization with the respective id and coordinates.
  * **Example:** `{"id": "Forced-Directed Layout", "graph": [{"id": "1", "x": "3", "y": 5}]}`

**Success Response:**
  * **Status Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/datasets/{dataset}/analyses/{analysis}/visualizations/{visualization}_** <br />
----
**Description:** Remove an visualization.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * analysis (_String_)
    * visualization (_String_)

**Success Response:**
  * **Status Code:** 204 No Content 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_