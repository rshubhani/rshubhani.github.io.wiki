This is the API technical writing samples 

Swaggerhub API URL : https://app.swaggerhub.com/apis/GharbySR/GharBySR/1.0.0


# Sample GharbySR API Documentation
## Introduction
 --> what is GharbySR 






: what is API all about; use this API fofr ... finance managemnt of online stores....

## How to connect to stripe api
...to connect to stripe api, you need to use https://api.stripe.com base url

you also need to register for an account on stripe.com, to be able to ahave full access...

## How to authencticate to the stripe api

go there ... do that... obtain stripe api

stripe api supports the following types of authentication
- bearer token ....

give an example how it may look like

authentication: 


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


