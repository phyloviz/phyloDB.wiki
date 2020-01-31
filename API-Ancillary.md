**GET _/datasets/{dataset}/isolates/{isolate}/ancillary_** <br />
----
**Description:** Obtain the ancillary details of an isolate.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * isolate (_String_)
  * **Query String:** page (_Optional_, _Integer_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A collection of ancillary details.
  * **Example:** `[{"Country": "Portugal", "Continent": "Europe"}]`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/datasets/{dataset}/isolates/{isolate}/ancillary/{ancillary}_** <br />
----
**Description:** Obtain a specific ancillary detail about an isolate.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * isolate (_String_)
    * ancillary (_String_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:** An ancillary detail.
  * **Example:** `{"Country": "Portugal"}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**POST _/datasets/{dataset}/isolates/{isolate}/ancillary_** <br />
----
**Description:** Create an ancillary detail about an isolate.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * isolate (_String_)
  * **Content Type:** application/json
  * **Description:** An ancillary detail.
  * **Example:** `{"Country": "Portugal"}`

**Success Response:**
  * **Status Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**PUT _/datasets/{dataset}/isolates/{isolate}/ancillary/{ancillary}_** <br />
----
**Description:** Update an ancillary detail.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * isolate (_String_)
    * ancillary (_String_)
  * **Content Type:** application/json
  * **Description:**  An ancillary detail.
  * **Example:** `{"Country": "Portugal"}`

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**DELETE _/datasets/{dataset}/isolates/{isolate}/ancillary/{ancillary}_** <br />
----
**Description:** Remove an ancillary detail of an isolate.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * isolate (_String_)
    * ancillary (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_