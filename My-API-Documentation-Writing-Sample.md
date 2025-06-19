This is the API technical writing samples 

Swaggerhub API URL : https://app.swaggerhub.com/apis/GharbySR/GharBySR/1.0.0


# Sample GharbySR API Documentation
## Introduction
Ghar by SR is a Canadian-based e-commerce shop specializing in handmade ceramic mugs and dinnerware. All products are sold exclusively through their online store, where customers can place orders and get real-time shipping updates. The company offers free delivery within Toronto and ships across Canada for a small fee.

This document outlines the *Ghar by SR website API*, which supports the functionality of their online storefront.


## How to connect to the Ghar By SR API? 
 
The GharbySR API is accessible via HTTPS at the below base URL: https://api.mymugshop.ca
You can interact with API using any standard HTTP client (such as Postman and Swagger). 

| Environment | Base URL |
|-------------|----------|
Production    | https://api.mymugshop.ca |

## GharbyRS API Authentication
Currently, the GharbySR API does not require authentication for accessing public endpoints. 


## GharbySR Endpoints

| S.No | Endpoints | Description | Codes | Response | 
|------||-----------|-------------|-------|----------|
| 1 | GET / products | Returns a list of available ceramic mugs | 200 OK | Products returned successfully |

### Response Example
[
  {
    "id": 1,
    "name": "Speckled Blue Mug",
    "price": 35.00,
    "stock": 12,
    "description": "Handmade mug with a speckled glaze and curved handle"
  }
]

| S.No | Endpoints | Description |
|------|-----------|-------------|
| 1 | POST/ orders | Submit orders for pickup or delivery |

### Request Body
{
  "customerName": "Sarah Mistry",
  "email": "sarah@example.com",
  "address": "123 Queen St W, Toronto, ON",
  "items": [
    { "productId": 1, "quantity": 2 },
    { "productId": 2, "quantity": 1 }
  ],
  "deliveryMethod": "pickup"
}

| Endpoints | Description | Codes | Response | 
|-----------|-------------|-------|----------|
| POST/ orders | Submit orders for pickup or delivery | 201 Created| Order placed successfully |
| POST/ orders | Submit orders for pickup or delivery | 400 Bad Request | Missing required fields like emails or items |
| POST/ orders | Submit orders for pickup or delivery | 500 Internal Server Error | Something went wrong on the server |

### Response Example
{
  "message": "Order placed successfully",
  "orderId": 12345
}



## request and responses of strip api

what requests you use

what can  you expect as a response.

## Funcaionality

what you can do with this api?

As a developer using strip api you can :

-  check the balance of the credit card

'GET' operation is possible for this request
End-point for this operation: '{{baseUrl}}/v1/balance'

Response will return standard codes

response CODE 200 OK
response Code 400 Bad Request

{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "cad",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "cad",
            "source_types": {
                "card": 0
            }



### Parameters


'expand[0]' - this is when you should use it, type, otional/mandatory; do we have prefixed values; enter an example...


