# Taxon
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
  * 404 Not Found <br />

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

# Locus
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
  * 404 Not Found <br />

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
  * 404 Not Found <br />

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

# Allele

**GET _/taxons/{taxon}/loci/{locus}/alleles_** <br />
----
**Description:** Obtain the alleles defined in a locus.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * locus (_String_)
  * **Query String:** page (_Optional_, _Integer_)
  * **Headers:**
    * **Accept:** application/json, application/octet-stream

**Success Response:**
  * **Status Code:** 200 OK
  * **Content Type:** application/json, application/octet-stream
  * **Description:** Collection of alleles including the respective ids and sequences.
  * **Example:** `[{"id": "1", "sequence": "ACTGATGA"}]`

**Role:** _User_

**GET _/taxons/{taxon}/loci/{locus}_** <br />
----
**Description:** Obtain a specific locus within a taxonomic unit.

**Request:**
  * **URI Params:**
    * taxon: _String_
    * locus: _String_

**Success Response:**
  * **Code:** 200 Ok
  * **Content Type:** application/json
  * **Content Schema:** Object that contains:
    * id (_Required_, _String_)
    * description (_Optional_, _String_)
  *  **Content Example:** `{"id": "aroe", "description": "description"}`
* **Error Responses:**
  * 400 Bad Request <br />
  * 404 Not Found <br />

**Role:** _User_

**GET _/taxons/{taxon}/loci/{locus}/schemas_** <br />
----
**Description:** Obtain the schemas which contains the locus.

**Request:**
  * **URI Params:**
    * taxon: _String_
    * locus: _String_

**Success Response:**
  * **Code:** 200 Ok
  * **Content Type:** application/json
  * **Content Schema:** Array of objects where each one contains:
    * id (_Required_, _String_)
    * description (_Optional_, _String_)
  *  **Content Example:** `[{"id": "MLST", "description": "description"}]`
* **Error Responses:**
  * 400 Bad Request <br />
  * 404 Not Found <br />

**Role:** _User_

**POST _/taxons/{taxon}/loci_** <br />
----
**Description:** Create a locus within a taxonomic unit.

**Request:**
  * **Content Type:** application/json
  * **Content Schema:** Object that contains:
    * id (_Required_, _String_)
    * description (_Optional_, _String_)
  * **Content Example:** `{"id": "aroe", "description": "description"}`

**Success Response:**
  * **Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**PUT _/taxons/{taxon}/loci/{locus}_** <br />
----
**Description:** Update a locus.

**Request:**
  * **URI Params:**
    * taxon: _String_
  * **Content Type:** application/json
  * **Content Schema:** Object that contains:
    * id (_Required_, _String_)
    * description (_Optional_, _String_)
  * **Content Example:** `{"id": "aroe", "description": "description"}`

**Success Response:**
  * **Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

**DELETE _/taxons/{taxon}/loci/{locus}_** <br />
----
**Description:** Remove a locus.

**Request:**
  * **URI Params:**
    * taxon: _String_

**Success Response:**
  * **Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _Admin_

# Dataset
# Profile 
# Isolate
# Ancillary
# Coordinate
# Project
# Job