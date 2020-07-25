**GET _/datasets/{dataset}/isolates_**
----
**Description:** Obtain all the isolates within a dataset.

**Request:**
  * **URI Params:**
    * dataset (_UUID_)
  * **Query String:**
    * page (_Optional_, _Integer_)
  * **Accept:**
    * application/json
    * application/octet-stream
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
  * **Example:** `[{"id": "AU106", "description": "description"}]`

**Error Responses:**
  * 400 Bad Request
  * 401 Unauthorized

**Role:** _User_
