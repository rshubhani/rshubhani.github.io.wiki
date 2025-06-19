This is the API technical writing samples. 
Swaggerhub API URL : https://app.swaggerhub.com/apis/GharbySR/GharBySR/1.0.0

## Table of Contents

## 1. [Introduction](#Introduction)
- [Features Covered](#Features-Covered-in-the-API-Document)
- [How to connect to the Ghar By SR API](#How-to-connect-to-the-Ghar-By-SR-API)
- [GharbySR Endpoints](#GharbySR-Endpoints)
- [What I Leaned in this project](#What-I-Leaned-in-this-project)
- [Using Reusable Components in GharbySR API](#Using-Reusable-Components-in-GharbySR-API)

# Sample GharbySR API Documentation
## Introduction
Ghar by SR is a Canadian-based e-commerce shop specializing in handmade ceramic mugs and dinnerware. All products are sold exclusively through their online store, where customers can place orders and get real-time shipping updates. The company offers free delivery within Toronto and ships across Canada for a small fee.

This document outlines the Ghar by SR website API, which supports the functionality of their online storefront.

## Features Covered in the API Document
- OpenAPI 3.0 YAML specification
- Use of `ApiKeyAuth` for simulating secure endpoints
- Endpoints explained for:
  - Viewing products (`GET /products`)
  - Submitting orders (`POST /orders`)
  - Contacting support (`POST /contact`)
  - Admin-only reports (`GET /admin/reports`)
- Standardized error responses using reusable schema


## How to connect to the Ghar By SR API? 
 
The GharbySR API is accessible via HTTPS at the below base URL:

| Environment | Base URL |
|-------------|----------|
|**Production**    | https://api.mymugshop.ca |
|**Mock Server URL** | https://virtserver.swaggerhub.com/GharbySR/GharBySR/1.0.0 | 

You can interact with API using any standard HTTP client (such as Postman and Swagger). 

### GharbySR API Authentication
Currently, the GharbySR API does not require authentication for accessing public endpoints. 

### Authentication Simulation
The '/admin/reports' endpoint simulates an admin-only route using an API key. Clients must include the below header: 
'X-API-Key: your-api-key-here'
> Note: This is for documentation purposes only — no real validation occurs.

## GharbySR Endpoints

##1
| Endpoints | Description | Codes | Response | 
|-----------|-------------|-------|----------|
| GET / admin/report| This endpoint returns basic sales reports and is secured using an API key | 200 OK | Successful |
| GET / admin/report| This endpoint returns basic sales reports and is secured using an API key | 401 Unauthorized| Missing or invalid API key|

### Error Response Example
<pre>
{
  "status": 401,
  "error": "Unauthorized",
  "message": "Missing or invalid API key"
}
</pre>

##2
| Endpoints | Description | Codes | Response | 
|-----------|-------------|-------|----------|
| GET / products | Returns a list of available ceramic mugs | 200 OK | Products returned successfully |

### Response Example
<pre>
[
  `{`
    `"id": 1,`
    `"name": "Speckled Blue Mug",`
    `"price": 35.00,`
    `"stock": 12,`
    `"description": "Handmade mug with a speckled glaze and curved handle"`
  `}`
]
</pre>

##3
| Endpoints | Description |
|-----------|-------------|
| POST/ orders | Submit orders for pickup or delivery |

### Request Body
<pre>
{
  `"customerName": "Sarah Mistry",`
  `"email": "sarah@example.com",`
  `"address": "123 Queen St W, Toronto, ON",`
  `"items": [`
    `{ "productId": 1, "quantity": 2 },`
    `{ "productId": 2, "quantity": 1 }`
  `],`
  `"deliveryMethod": "pickup"`
}
</pre>


##4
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


##5
| S.No | Endpoints | Description |
|------|-----------|-------------|
| 3 | 'POST'/ contact| Submit a contact inquiry |

### Request Body
<pre>
{
  `"name": "John Doe",`
  `"email": "john@example.com",`
  `"message": "Do you do custom mug designs?"`
}
</pre>

##6
| Endpoints | Description | Codes | Response | 
|-----------|-------------|-------|----------|
| POST/ contact| Submit orders for pickup or delivery | 201 Created| Message received successfully |
| POST/ contact| Submit orders for pickup or delivery | 400 Bad Request | Missing required fields |
| POST/ contact| Submit orders for pickup or delivery | 500 Internal Server Error | Failed to submit |

### Response Example
<pre>
{
  `"message": "Thanks for contacting us. We’ll get back to you soon!"`
}
</pre>


# Using Reusable Components in GharbySR API
To keep the API documentation clean, reusable components were defined in Open API specification under the components section. These components include schemas for product data and error responses, which are used across multiple endpoints.

### Product Schema (used in successful responses)
The Product schema defines what each ceramic mug should look like. It's used by the GET /products endpoint to return a list of products.

Example Product Response:

<pre> 
{
  `"id": 1,`
  `"name": "Speckled Blue Mug",`
  `"price": 35.00,`
  `"stock": 12,`
  `"description": "Handmade mug with a speckled glaze and curved handle"`
}
</pre>

Instead of repeating this structure everywhere, it’s defined once in:

<pre>
`components:`
  `schemas:`
    `Product:`
      `type: object`
      `properties:`
        `id:`
          `type: integer`
        `name:`
          `type: string`
        `price:`
          `type: number`
        `stock:`
          `type: integer`
        `description:`
          `type: string`
</pre>

Then reused using:

<pre>
$ref: '#/components/schemas/Product' 
</pre>

So if the structure ever changes we only need to update it in one place.

### ErrorResponse Schema (used in all error responses)
The API also defines a reusable ErrorResponse schema to standardize how errors are returned from any endpoint.

Example Error Response:

<pre>
{
  `"status": 400,`
  `"error": "Bad Request",`
  `"message": "Missing required field: email"`
}
</pre>
This format is consistent across all endpoints where an error might occur — for example, in POST /orders, POST /contact, or GET /admin/reports.

Here’s how it's defined:

<pre>
`components:`
  `schemas:`
    `ErrorResponse:`
      `type: object`
      `properties:`
        `status:`
          `type: integer`
        `error:`
          `type: string`
        `message:`
          `type: string`
      `example:`
        `status: 400`
        `error: "Bad Request"`
        `message: "Missing required field: email"`
</pre>

And then reused like this:

<pre>
`responses:`
  `'400':`
    `description: Bad Request`
    `content:`
      `application/json:`
        `schema:`
          `$ref: '#/components/schemas/ErrorResponse'`
</pre>


# What I Learned in this Project
As a tech writer expanding into API documentation, this project helped me:

- Understand the structure of OpenAPI specifications
- Practice writing request/response bodies and examples
- Learn to define reusable components like schemas and error

[⬆ Back to Top](#table-of-contents)

