**GET _/datasets/{dataset}/profiles_** <br />
----
**Description:** Obtain all the profiles within a dataset.

**Request:**
  * **URI Params:** dataset (_UUID_)
  * **Query String:** page (_Optional_, _Integer_)
  * **Headers:**
    * **Accept:** application/json, application/octet-stream

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json, application/octet-stream
  * **Description:** A collection of profiles containing the respective ids, aka, and alleles ids.
  * **Example:** `[{"id": "1", "aka": "profile1", "alleles": ["1", "3"]}]`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/datasets/{dataset}/profiles/{profile}_** <br />
----
**Description:** Obtain a specific profile.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * profile (_String_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:** A profile containing the respective id, aka and alleles ids.
  * **Example:** `{"id": "1", "aka": "profile1", "alleles": ["1", "3"]}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**GET _/datasets/{dataset}/profiles/{profile}/isolates_** <br />
----
**Description:** Obtain the isolates related to a profile.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * profile (_String_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:** A collection of isolates containing the respective ids and descriptions.
  * **Example:** `[{"id": "AU106", "description": "description"}]`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**POST _/datasets/{dataset}/profiles_** <br />
----
**Description:** Create a profile within a dataset.

**Request:**
  * **URI Params:** dataset (_UUID_)
  * **Content Type:** application/json, application/octet-stream
  * **Description:** A profile or several profiles containing the respective id, aka and alleles ids.
  * **Example:** `{"id": "1", "aka": "profile1", "alleles": ["1", "3"]}`

**Success Response:**
  * **Status Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**PUT _/datasets/{dataset}/profiles/{profile}_** <br />
----
**Description:** Update a profile.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * profile (_String_)
  * **Content Type:** application/json
  * **Description:**  A profile containing the respective id, aka and alleles ids.
  * **Example:** `{"id": "1", "aka": "profile1", "alleles": ["1", "3"]}`

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/datasets/{dataset}/profiles/{profile}_** <br />
----
**Description:** Remove a profile.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * profile (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_