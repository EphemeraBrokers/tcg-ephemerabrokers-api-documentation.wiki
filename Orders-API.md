**Get own purchase history**
----
  _Fetch the purchase history of the authenticated user._

* **URL**

  /api/orders

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `apiKey=[string]`

   **Optional:**
 
   `page=[uint]` Up to 500 orders per page are returned.

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** JSON object with the user orders.

```
{
  "ordersCount":2,
  "orders":[
    {
      "merchantId":"898cdcde-cb07-4d35-a0a8-d9eb78fd6e70",
      "storeName":"Test",
      "items":[
        {
          "listingId":"fdd93318-5d65-40a1-a4fd-08d9f72c30ab",
          "name":"Loving Sacrifice, Maple (MT)",
          "quantity":1,
          "cashAmount":{
            "amount":71000,
            "currencyCode":"EUR"
          },
          "url":"/weiss-schwarz/BFR-S78-3890157265/BFR-S78-E002SECSEC",
          "imageUrl":"https://i.ibb.co/28wfSFP/f095eda85bd8.jpg",
          "imageUrls":[
            "https://i.ibb.co/28wfSFP/f095eda85bd8.jpg",
            "https://i.ibb.co/wMK4WdZ/14f1d739063c.jpg"
          ],
          "description":""
        }
      ],
      "billingAddress":null,
      "shippingAddress":{
        "name":"Seele",
        "addressLine1":"432 Park Avenue",
        "addressLine2":"",
        "city":"New York",
        "postalCode":"10022",
        "country":"US",
        "state":"NY"
      },
      "phoneNumber":"",
      "cashAmount":{
        "amount":71000,
        "currencyCode":"EUR"
      },
      "trackingInformation":[
        
      ],
      "shipmentDetails":"",
      "createdAt":"2022-03-11T23:01:34Z",
      "orderId":"1cbb5222-964e-4d2e-0a80-08da03b3239a",
      "allowCryptoPayments":false
    },
    {
      "merchantId":"7864b836-e711-4c17-bb77-b12cb7ae5f12",
      "storeName":"Yuunagi",
      "items":[
        ...
      ],
      "billingAddress":null,
      "shippingAddress":{
        ...
      },
      "phoneNumber":"",
      "cashAmount":{
        "amount":110000,
        "currencyCode":"USD"
      },
      "trackingInformation":[
        
      ],
      "shipmentDetails":"",
      "createdAt":"2022-03-08T00:14:09Z",
      "orderId":"03a09551-978d-4fea-6b2a-08da00989d8f",
      "allowCryptoPayments":false
    }
  ]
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
  'https://tcg.ephemerabrokers.com/api/orders', 
  data={'apiKey': '<Secret API key>', 'page': 0})
print(response.json())
```

* **Notes:**

Orders are returned from the most recent to the oldest one.

**Get orders to fulfill**
----
  _Fetch the orders to fulfill (sales) of the authenticated user._

* **URL**

  /api/orders/to-fulfill

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `apiKey=[string]`

   **Optional:**
 
   `page=[uint]` Up to 500 orders per page are returned.

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** JSON object with the orders to fulfill. The format is the same as for the `/api/orders` endpoint, however, buyers' phone numbers are also returned as some carriers require this information.
 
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
  'https://tcg.ephemerabrokers.com/api/orders/to-fulfill', 
  data={'apiKey': '<Secret API key>', 'page': 0})
print(response.json())
```

* **Notes:**

Orders are returned from the most recent to the oldest one.

Only the orders not yet delivered are returned.

**Update an order shipment details**
----

* **URL**

  /api/order/update-shipment-details

* **Method:**
  
  `POST`
  
*  **JSON Body**

```
{
  "ApiKey":"<required>",
  "OrderId":"<required>",
  "ShipmentDetails":"<optional string, 1000 characters maximum>",
  "TrackingInformation":[
    {
      "Carrier":"<string, 50 characters maximum>",
      "TrackingNumber":"<string, 128 characters maximum>"
    },
    ... (10 tracking numbers maximum)
  ]
}
```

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
import json
import requests

payload = {
  "ApiKey": "<Secret API key>",
  "OrderId": "<uuid>",
  "TrackingInformation": [
    {
      "Carrier":"UPS",
      "TrackingNumber":"EZ4000000004"
    }
  ]
}

response = requests.post('https://tcg.ephemerabrokers.com/api/order/update-shipment-details', json.dumps(payload))
print(response.json())
```

**Get information about an order**
----

* **URL**

  /api/order

* **Method:**
  
  `POST`
  
*  **URL Params**

   **Required:**
 
   `orderId=[uuid]`

   **Optional:**
 
   `apiKey=[string]`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** JSON object with the order information.

```
{
  "merchantId":"898cdcde-cb07-4d35-a0a8-d9eb78fd6e70",
  "storeName":"Test",
  "items":[
    {
      "listingId":"fdd93318-5d65-40a1-a4fd-08d9f72c30ab",
      "name":"Loving Sacrifice, Maple (MT)",
      "quantity":1,
      "cashAmount":{
        "amount":71000,
        "currencyCode":"EUR"
      },
      "url":"/weiss-schwarz/BFR-S78-3890157265/BFR-S78-E002SECSEC",
      "imageUrl":"https://i.ibb.co/28wfSFP/f095eda85bd8.jpg",
      "imageUrls":[
        "https://i.ibb.co/28wfSFP/f095eda85bd8.jpg",
        "https://i.ibb.co/wMK4WdZ/14f1d739063c.jpg"
      ],
      "description":""
    }
  ],
  "billingAddress":null,
  "shippingAddress":null,
  "phoneNumber":null,
  "cashAmount":{
    "amount":71000,
    "currencyCode":"EUR"
  },
  "trackingInformation":null,
  "shipmentDetails":null,
  "createdAt":"2022-03-11T23:01:34Z",
  "orderId":"1cbb5222-964e-4d2e-0a80-08da03b3239a",
  "allowCryptoPayments":false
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
  'https://tcg.ephemerabrokers.com/api/order', 
  data={'apiKey': '<Secret API key>', 'orderId': 0})
print(response.json())
```

* **Notes:**

Shipping details are only returned when the API key of the buyer or seller is used.
