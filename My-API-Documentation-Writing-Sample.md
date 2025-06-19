This is the API technical writing samples. 
Swaggerhub API URL : https://app.swaggerhub.com/apis/GharbySR/GharBySR/1.0.0

## Table of Contents

- [Introduction](#Introduction)
- [Features Covered](#Features Covered in the API Document)



# Sample GharbySR API Documentation
## Introduction
Ghar by SR is a Canadian-based e-commerce shop specializing in handmade ceramic mugs and dinnerware. All products are sold exclusively through their online store, where customers can place orders and get real-time shipping updates. The company offers free delivery within Toronto and ships across Canada for a small fee.

This document outlines the Ghar by SR website API, which supports the functionality of their online storefront.


## Features Covered in the API Document

## How to connect to the Ghar By SR API? 
 
The GharbySR API is accessible via HTTPS at the below base URL:

| Environment | Base URL |
|-------------|----------|
|**Production**    | https://api.mymugshop.ca |
|**Mock Server URL** | https://virtserver.swaggerhub.com/GharbySR/GharBySR/1.0.0 | 

You can interact with API using any standard HTTP client (such as Postman and Swagger). 

## GharbyRS API Authentication
Currently, the GharbySR API does not require authentication for accessing public endpoints. 


## GharbySR Endpoints

| S.No | Endpoints | Description | Codes | Response | 
|------|-----------|-------------|-------|----------|
| 1 | GET / products | Returns a list of available ceramic mugs | 200 OK | Products returned successfully |

### Response Example
<pre>
[
  {
    "id": 1,
    "name": "Speckled Blue Mug",
    "price": 35.00,
    "stock": 12,
    "description": "Handmade mug with a speckled glaze and curved handle"
  }
]
</pre>

| S.No | Endpoints | Description |
|------|-----------|-------------|
| 2 | POST/ orders | Submit orders for pickup or delivery |

### Request Body
<pre>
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
</pre>

| Endpoints | Description | Codes | Response | 
|-----------|-------------|-------|----------|
| POST/ orders | Submit orders for pickup or delivery | 201 Created| Order placed successfully |
| POST/ orders | Submit orders for pickup or delivery | 400 Bad Request | Missing required fields like emails or items |
| POST/ orders | Submit orders for pickup or delivery | 500 Internal Server Error | Something went wrong on the server |

### Response Example
<pre>
{
  "message": "Order placed successfully",
  "orderId": 12345
}
</pre>

| S.No | Endpoints | Description |
|------|-----------|-------------|
| 3 | POST/ contact| Submit a contact inquiry |

### Request Body
<pre>
{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "Do you do custom mug designs?"
}
</pre>


| Endpoints | Description | Codes | Response | 
|-----------|-------------|-------|----------|
| POST/ orders | Submit orders for pickup or delivery | 201 Created| Message received successfully |
| POST/ orders | Submit orders for pickup or delivery | 400 Bad Request | Missing required fields |
| POST/ orders | Submit orders for pickup or delivery | 500 Internal Server Error | Failed to submit |

### Response Example
<pre>
{
  "message": "Thanks for contacting us. We’ll get back to you soon!"
}
</pre>




