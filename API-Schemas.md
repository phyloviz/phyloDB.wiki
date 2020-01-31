**GET _/taxons/{taxon}/schemas_** <br />
----
**Description:** Obtain the schemas of a taxon.

**Request:**
  * **URI Params:** taxon (_String_)
  * **Query String:** * page (_Optional_, _Integer_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A collection of schemas containing the respective ids and descriptions.
  * **Example:** `[{"id": "MLST", "description": "description"}]`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/taxons/{taxon}/schemas/{schema}_** <br />
----
**Description:** Obtain a specific schema within a taxonomic unit.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * schema (_String_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:**  A schema containing the respective id and description.
  * **Example:** `{"id": "MLST", "description": "description"}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**GET _/taxons/{taxon}/schemas/{schema}/loci_** <br />
----
**Description:** Obtain the loci which compose the schema.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * schema(_String_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description** Collection of loci with the respective ids and descriptions:
  * **Example:** `[{"id": "aroe", "description": "description"}]`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**POST _/taxons/{taxon}/schemas_** <br />
----
**Description:** Create a schema of a taxonomic unit.

**Request:**
  * **URI Params:** taxon (_String_)
  * **Content Type:** application/json
  * **Description:** A schema containing the respective id, description and loci ids.
  * **Example:** `{"id": "MLST", "description": "description", "loci": ["aroe", "aroa"]}`

**Success Response:**
  * **Status Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**PUT _/taxons/{taxon}/schemas/{schema}_** <br />
----
**Description:** Update a schema.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * schema(_String_)
  * **Content Type:** application/json
  * **Description:** A schema containing the respective id, description and loci ids.
  * **Example:** `{"id": "MLST", "description": "description", "loci": ["aroe", "aroa"]}`

**Success Response:**
  * ** Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**DELETE _/taxons/{taxon}/schemas/{schema}_** <br />
----
**Description:** Remove a schema.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * schema(_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_
