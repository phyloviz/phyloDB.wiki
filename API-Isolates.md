**GET _/datasets/{dataset}/isolates_**
----
**Description:** Obtain all the isolates within a dataset.

**Request:**
  * **URI Params:**
    * dataset (_String_)
  * **Query String:**
    * page (_Integer_, _Optional_)
  * **Example:** 
```
curl --location --request PUT 'http://localhost:8080/taxons/bbacilliformis?provider=google'
     --header 'Content: application/json'
     --header 'Content-Type: application/json'
     --header 'Authorization: Bearer {Authorization Token}
     --data-raw '{
         "id": "bbacilliformis",
         "description": "demo2"
     }'
```

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** A collection of isolates containing the respective ids and description or containing the respective id, the related profile and the ancillary details.
  * **Content Type:**
    * application/json
    * application/octet-stream
  * **Example:** 
```
[{"id": "AU106", "description": "description"}]
```

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/datasets/{dataset}/isolates/{isolate}_**
----
**Description:** Obtain a specific profile.

**Request:**
  * **URI Params:** 
    * dataset (_UUID_)
    * isolate (_String_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** An isolate containing the respective id and description.
  * **Content Type:** 
    * application/json
  * **Example:** 
```
{"id": "AU106", "description": "description"}
```

* **Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**GET _/datasets/{dataset}/isolates/{isolate}/profile_**
----
**Description:** Obtain the profile related to an isolate.

**Request:**
  * **URI Params:**
    * dataset (_String_)
    * isolate (_String_)

**Success Response:**
  * **Status Code:** 200 OK
  * **Content:** A profile containing the respective id, aka, and alleles ids.
  * **Content Type:**
    * application/json
  * **Example:** 
```
[{"id": "1", "aka": "profile1", "alleles": ["1", "3"]}]
```

* **Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**POST _/datasets/{dataset}/isolates_**
----
**Description:** Create an isolate within a dataset.

**Request:**
  * **URI Params:** dataset (_UUID_)
  * **Content Type:** application/json, application/octet-stream
  * **Description:** An isolate containing the id and description, or several isolates containing the respective id, the related profile and the ancillary details.
  * **Example:** 
```
{"id": "AU106", "description": "description"}
```

**Success Response:**
  * **Status Code:** 201 Created 

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**PUT _/datasets/{dataset}/isolates/{isolate}_**
----
**Description:** Update an isolate.

**Request:**
  * **URI Params:** 
    * dataset (_String_)
    * isolate (_String_)
  * **Content Type:** application/json
  * **Content:** An isolate containing the respective id and description.
  * **Example:** 
```
{"id": "AU106", "description": "description"}
```

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**PUT _/datasets/{dataset}/isolates/{isolate}/profiles/{profile}_**
----
**Description:** Relate a profile to an isolate.

**Request:**
  * **URI Params:** 
    * dataset (_String_)
    * isolate (_String_)
    * profile (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/datasets/{dataset}/isolates/{isolate}_**
----
**Description:** Remove an isolate.

**Request:**
  * **URI Params:** 
    * dataset (_String_)
    * isolate (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_

**DELETE _/datasets/{dataset}/isolates/{isolate}/profiles/{profile}_**
----
**Description:** Remove the profile of an isolate.

**Request:**
  * **URI Params:** 
    * dataset (_String_)
    * isolate (_String_)
    * profile (_String_)

**Success Response:**
  * **Status Code:** 204 No Content

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_