# Taxon
**GET Taxons** <br />
----
* **Description:** Get all taxonomic units.
* **URI:** _/taxons_
* **Method:** _GET_
* **Success Response:**<br />
  *  **Code:** 200 OK <br />
  *  **Content:** `{ "taxons": [{"id": "salmonella", "description": "description"}] }`<br />
      * taxons (_array[object]_): required <br />
      * id (_String_): required <br />
      * description (_String_): Optional <br />

**GET Taxon** <br />
----
* **Description:** Get a specific taxonomic unit.
* **URI:** _/taxons/{taxon}_
* **Method:** _GET_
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


# Locus
# Allele
# Dataset
# Profile 
# Isolate
# Ancillary
# Coordinate
# Project
# Job