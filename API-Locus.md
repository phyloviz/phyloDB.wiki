**GET _/taxons/{taxon}/loci_** <br />
----
**Description:** Obtain loci within a taxon.

**Request:**
  * **URI Params:** taxon (_String_)
  * **Query String:**
    * page (_Optional_, _Integer_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json
  * **Description:** A collection of loci containing the respective ids and descriptions.
  * **Example:** `[{"id": "aroe", "description": "description"}]`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/taxons/{taxon}/loci/{locus}_** <br />
----
**Description:** Obtain a specific locus within a taxonomic unit.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * locus (_String_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:**  A locus containing the respective id and description
  * **Example:** `{"id": "aroe", "description": "description"}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**GET _/taxons/{taxon}/loci/{locus}/schemas_** <br />
----
**Description:** Obtain the schemas which contains the locus.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * locus (_String_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description** Collection of schemas with the respective ids and descriptions:
  * **Example:** `[{"id": "MLST", "description": "description"}]`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**POST _/taxons/{taxon}/loci_** <br />
----
**Description:** Create a locus within a taxonomic unit.

**Request:**
  * **URI Params:** taxon (_String_)
  * **Content Type:** application/json
  * **Description:** A locus containing the respective id and description.
  * **Example:** `{"id": "aroe", "description": "description"}`

**Success Response:**
  * **Status Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**PUT _/taxons/{taxon}/loci/{locus}_** <br />
----
**Description:** Update a locus.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * locus (_String_)
  * **Content Type:** application/json
  * **Description:** A locus containing the respective id and description
  * **Example:** `{"id": "aroe", "description": "description"}`

**Success Response:**
  * ** Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**DELETE _/taxons/{taxon}/loci/{locus}_** <br />
----
**Description:** Remove a locus.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * locus (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

