# Taxon
**GET _/taxons_** <br />
----
**Description:** Obtain all taxonomic units.

**Request:**
  * **Query String:**
    * page (_Optional_, _Integer_)

**Success Response:**
  * **Code:** 200 OK
  * **Content Type:** application/json
  * **Content Schema:** Array of objects where each one contains:
    * id (_Required_, _String_)
    * description (_Optional_, _String_)
  *  **Content Example:** `[{"id": "salmonella", "description": "description"}]`

**Authorization:** _User_

**GET _/taxons/{taxon}_** <br />
----
**Description:** Obtain a specific taxonomic unit.

**Request:**
  * **URI Params:**
    * taxon: _String_

**Success Response:**
  * **Code:** 200 Ok
  * **Content Type:** application/json
  * **Content Schema:** Object that contains:
    * id (_Required_, _String_)
    * description (_Optional_, _String_)
  *  **Content Example:** `{"id": "salmonella", "description": "description"}`
* **Error Responses:**
  * 400 Bad Request <br />
  * 404 Not Found <br />

**Authorization:** _User_

**POST _/taxons_** <br />
----
**Description:** Create a taxonomic unit.

**Request:**
  * **Content Type:** application/json
  * **Content Schema:** Object that contains:
    * id (_Required_, _String_)
    * description (_Optional_, _String_)
  * **Content Example:** `{"id": "salmonella", "description": "description"}`

**Success Response:**
  * **Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Authorization:** _Admin_

**PUT _/taxons/{taxon}_** <br />
----
**Description:** Update a taxonomic unit.

**Request:**
  * **URI Params:**
    * taxon: _String_
  * **Content Type:** application/json
  * **Content Schema:** Object that contains:
    * id (_Required_, _String_)
    * description (_Optional_, _String_)
  * **Content Example:** `{"id": "salmonella", "description": "description"}`

**Success Response:**
  * **Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Authorization:** _Admin_

**DELETE _/taxons/{taxon}_** <br />
----
**Description:** Remove a taxonomic unit.

**Request:**
  * **URI Params:**
    * taxon: _String_

**Success Response:**
  * **Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Authorization:** _Admin_

# Locus
# Allele
# Dataset
# Profile 
# Isolate
# Ancillary
# Coordinate
# Project
# Job