# Listings API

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
    **Content:** JSON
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
  ]
}
```
 
* **Error Response:**

  <_Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be liste d here. It might seem repetitive, but it helps prevent assumptions from being made where they should be._>

  * **Code:** 401 Unauthorized <br />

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
