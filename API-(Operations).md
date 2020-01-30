# Taxon
**GET _/taxons_** <br />
----
* **Description:** Get all taxonomic units.
* **Success Response:**<br />
  *  **Code:** 200 OK <br />
  *  **Content:** `[{"id": "salmonella", "description": "description"}]`<br />
      * id (_String_): required <br />
      * description (_String_): Optional <br />

**GET _/taxons/{taxon}_** <br />
----
* **Description:** Get a specific taxonomic unit.
* **URI Params**
  * taxon: _String_
* **Success Response:**<br />
  *  **Code:** 200 Ok <br />
  *  **Content:** `{"id": "salmonella", "description": "description"}`<br />
      * id (_String_): required <br />
      * description (_String_): Optional <br />
* **Error Response:**
  * **Code:** 400 Bad Request <br />
  * **Content:** `{ message : "error message" }`
      * message (_String_): required <br />
OR
  * **Code:** 404 Not Found <br />
  * **Content:** `{ message : "error message" }`
      * message (_String_): required <br />

**POST _/taxons_** <br />
----
* **Description:** Create a taxonomic unit.
* **Success Response:**<br />
  *  **Code:** 201 Created <br />
* **Error Response:**
  * **Code:** 400 Bad Request <br />
  * **Content:** `{ message : "error message" }`
      * message (_String_): required <br />
OR
  * **Code:** 401 Unauthorized <br />
  * **Content:** `{ message : "error message" }`
      * message (_String_): required <br />

# Locus
# Allele
# Dataset
# Profile 
# Isolate
# Ancillary
# Coordinate
# Project
# Job