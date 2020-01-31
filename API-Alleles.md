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

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/taxons/{taxon}/loci/{locus}/alleles/{allele}_** <br />
----
**Description:** Obtain a specific allele within a locus.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * locus (_String_)
    * allele (_String_)

**Success Response:**
  * **Status Code:** 200 Ok
  * **Content Type:** application/json
  * **Description:** Allele with the respective id and sequence.
  * **Example:** `{"id": "1", "sequence": "ACTGATGA"}`

* **Error Responses:**
  * 400 Bad Request <br />
  * 401 Unauthorized <br />

**Role:** _User_

**POST _/taxons/{taxon}/loci/{locus}/alleles_** <br />
----
**Description:** Create an allele within a locus.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * locus (_String_)
  * **Content Type:** application/json
  * **Description:** Allele with the respective id and sequence. If it is a private allele must include the project id.
  * **Example:** `{"id": "1", "sequence": "ACTGATGA", "project_id": "8f4d82c1-3533-4950-be54-858b60841eb5"}`

**Success Response:**
  * **Status Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**PUT _/taxons/{taxon}/loci/{locus}/alleles/{allele}_** <br />
----
**Description:** Update a locus.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * locus (_String_)
    * allele (_String_)
  * **Content Type:** application/json
  * **Description:** Allele with the respective id and sequence.
  * **Example:** `{"id": "1", "sequence": "ACTGATGA"}`

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/taxons/{taxon}/loci/{locus}/alleles/{allele}_** <br />
----
**Description:** Remove an allele.

**Request:**
  * **URI Params:**
    * taxon (_String_)
    * locus (_String_)
    * allele (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_
