**GET _/taxons_** <br />
----
**Description:** Obtain all taxonomic units.

**Request:**
  * **Query String:** page (_Optional_, _Integer_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A collection of taxonomic units containing the respective ids and descriptions.
  * **Example:** `[{"id": "salmonella", "description": "description"}]`

**Error Responses:**
  * 401 Unauthorized

**Role:** _User_

**GET _/taxons/{taxon}_** <br />
----
**Description:** Obtain a specific taxonomic unit.

**Request:**
  * **URI Params:** taxon (_String_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:** A taxonomic unit containing the respective id and description.
  * **Example:** `{"id": "salmonella", "description": "description"}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**POST _/taxons_** <br />
----
**Description:** Create a taxonomic unit.

**Request:**
  * **Content Type:** application/json
  * **Description:** A taxonomic unit containing the respective id and description.
  * **Example:** `{"id": "salmonella", "description": "description"}`

**Success Response:**
  * **Status Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**PUT _/taxons/{taxon}_** <br />
----
**Description:** Update a taxonomic unit.

**Request:**
  * **URI Params:** taxon (_String_)
  * **Content Type:** application/json
  * **Description:** A taxonomic unit containing the respective id and description.
  * **Example:** `{"id": "salmonella", "description": "description"}`

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**DELETE _/taxons/{taxon}_** <br />
----
**Description:** Remove a taxonomic unit.

**Request:**
  * **URI Params:** taxon (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_