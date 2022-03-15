**Get own user listings**
----
  _Fetch the listings of the authenticated user._

* **URL**

  /api/listings

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `apiKey=[string]`

   **Optional:**
 
   `page=[uint]` Up to 500 listings per page are returned.

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** JSON object with the user listings.

```
{
  "sections":[
    "wixoss",
    "weiss-schwarz/jp",
    "weiss-schwarz"
  ],
  "listingsCount":3,
  "listings":[
    {
      "id":"f730f614-cc53-4678-05fa-08d9f25edc88",
      "name":"“美しき天才少女”牧瀬 紅莉栖 (NM)",
      "condition":"TcgNearMint",
      "cashAmount":{
        "amount":200000,
        "currencyCode":"USD"
      },
      "maxQuantity":2,
      "productUrl":"/weiss-schwarz/jp/STG-S60-679740590/STG-S60-T10SPSP",
      "imageUrl":"weiss-schwarz/jp/STG-S60-679740590/3770e6f5209136399d406844efea741d12ec01f5.png"
    },
    {
      "id":"bd37c0b5-33d1-4c73-ba83-08d9f024f302",
      "name":"At =Noll=, the Opened Gate (NM)",
      "condition":"TcgNearMint",
      "cashAmount":{
        "amount":99600,
        "currencyCode":"USD"
      },
      "maxQuantity":50,
      "productUrl":"/wixoss/D01/WXDi-D01-001[EN]ST",
      "imageUrl":"wixoss/D01/64d17f36529c6fa93937b207609814b306e68499.jpg"
    },
    {
      "id":"c529ff14-d8a8-49d8-4fe8-08d9f43e7466",
      "name":"Loving Sacrifice, Maple (NM)",
      "condition":"TcgNearMint",
      "cashAmount":{
        "amount":60000,
        "currencyCode":"USD"
      },
      "maxQuantity":1,
      "productUrl":"/weiss-schwarz/BFR-S78-3890157265/BFR-S78-E002SECSEC",
      "imageUrl":"weiss-schwarz/BFR-S78-3890157265/2bf9474c8f4ac6238c0417c25ef3a6ecf09ac790.png"
    }
  ],
  "storeName": "My Test Store"
}
```
 
* **Error Response:**

  * **Code:** 401 Unauthorized <br />

  OR

  * **Code:** 404 Not found <br />

  OR

  * **Code:** 500 Internal error <br />

* **Sample Call:**

```Python
import requests

response = requests.post(
  'https://tcg.ephemerabrokers.com/api/listings', 
  data={'apiKey': '<Secret API key>', 'page': 0})
print(response.json())
```

* **Notes:**

Hidden listings or listings on hidden products won't be returned.

**Add or update a user listing**
----

* **URL**

  /api/listing/add-or-update

* **Method:**
  
  `POST`
  
*  **JSON Body**

```
{
  "ApiKey":"<required>",
  "ProductId":"<same as the product page decoded URL, e.g. weiss-schwarz/jp/STG/S60-T10SPSP>",
  "CashAmount":{
    "amount":200000,
    "currencyCode":"USD"
  },
  "Id":"<optional, ID of the listing to update",
  "MaxQuantity":2,
  "Condition":"TcgNearMint",
  "Comments":"For testing purposes only",
  "Metadata":"{ \"cardFrontImageUrls\": [\"https://foo/bar/123.png\"], \"cardBackImageUrls\": [\"https://foo/bar/456.png\"] }"
}
```

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** JSON object with the newly added or updated listing data.

```
{
  "id":"f730f614-cc53-4678-05fa-08d9f25edc88",
  "name":"“美しき天才少女”牧瀬 紅莉栖 (NM)",
  "productId":"weiss-schwarz/jp/STG/S60-T10SPSP",
  "condition":"TcgNearMint",
  "comments":"For testing purposes only",
  "cashAmount":{
    "amount":200000,
    "currencyCode":"USD"
  },
  "maxQuantity":2,
  "metadata":"{ \"cardFrontImageUrls\": [\"https://foo/bar/123.png\"], \"cardBackImageUrls\": [\"https://foo/bar/456.png\"] }"
}
```
 
* **Error Response:**

  * **Code:** 401 Unauthorized <br />

  OR

  * **Code:** 404 Not found <br />

  OR

  * **Code:** 500 Internal error <br />

* **Sample Call:**

```Python
import json
import requests

payload = {
  "ApiKey": "<Secret API key>",
  "ProductId": "weiss-schwarz/jp/STG/S60-T10SPSP>",
  "CashAmount": {
    "amount": 200000,
    "currencyCode": "USD"
  },
  "Id": "<optional, ID of the listing to update",
  "MaxQuantity": 2,
  "Condition": "TcgNearMint",
  "Comments": "For testing purposes only",
  "Metadata": "{ \"cardFrontImageUrls\": [\"https://foo/bar/123.png\"], \"cardBackImageUrls\": [\"https://foo/bar/456.png\"] }"
}

response = requests.post('https://tcg.ephemerabrokers.com/api/listing/add-or-update', json.dumps(payload))
print(response.json())
```

* **Notes:**

Cash amounts are expected to be in the minor currency unit. For example, enter 7034 for €70.34.

Currency codes are ISO 4217 formatted.

Metadata is a JSON serialized string.

Condition can either be `TcgMint`,  `TcgNearMint`,  `TcgLightPlayed`, `TcgModeratelyPlayed`, `TcgHeavyPlayed`, `TcgGraded`. For the `TcgGraded` condition, the metadata should also include the grading company grade. For instance:
```
"grade":{
  "beckett":{
    "certificateNumber":"123456",
    "grade":"BGS_9_5"
  }
}
```

Keep in mind that the metadata has to be a JSON serialized string.

Card listings must include image URLs for both the front and back of the card if its value is above 20 USD, 15 EUR or 15 GBP.

You can only edit your own listings.

**Delete a user listing**
----

* **URL**

  /api/listing/delete

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `apiKey=[string]`

   `listingId=[uuid]`

* **Success Response:**
  
  * **Code:** 200 <br />    
 
* **Error Response:**

  * **Code:** 401 Unauthorized <br />

  OR

  * **Code:** 404 Not found <br />

  OR

  * **Code:** 500 Internal error <br />

* **Sample Call:**

```Python
import requests

response = requests.post(
  'https://tcg.ephemerabrokers.com/api/delete', 
  data={'apiKey': '<Secret API key>', 'listingId': '<ID of the listing to delete>'})
print(response.json())
```

* **Notes:**

You can only delete your own listings.

**Get store listings**
----
  _Fetch the listings of a store._

* **URL**

  /api/listings/store

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `id=[uuid]` The ID of the merchant.

   **Optional:**
 
   `page=[uint]` Up to 500 listings per page are returned.

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** JSON object with the store listings. Same as for the `/listings/me` endpoint.
 
* **Error Response:**

  * **Code:** 401 Unauthorized <br />

  OR

  * **Code:** 404 Not found <br />

  OR

  * **Code:** 500 Internal error <br />

* **Sample Call:**

```Python
import requests

response = requests.post(
  'https://tcg.ephemerabrokers.com/api/listings/store', 
  data={'id': '<Merchant ID>', 'page': 0})
print(response.json())
```
