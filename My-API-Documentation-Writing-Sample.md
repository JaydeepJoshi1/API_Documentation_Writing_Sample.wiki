This is the technical writing portfolio of Jaydeep Joshi

# Sample Stripe API Documentation 

## Introduction 

- What is Stripe; What's this API all about; use this API for ... finance management of online stores...

## How to connect to the stripe API

- Use this link to connect the stripe API =>  https://api.stripe.com BASE URL.
To get full access, Register your account on stripe.com 

## How to Authenticate to the stripe API

- Go there... do that ... obtain the API key.
Stripe API supports the following types of Authentication:
Bearer token...
Give an Example how it may look like:
"Authorization: Bearer sk_test_51NlB61SACfqymxAr93rPaGUUvRUPU2xGdwgDfovG1uUQFhpPdZIev1zgGN4OeuJFA4YN0tWLdFiNxEDxq9H3adnL000xziCmmo"

## Requests and Responses of the Stripe API

- What are the request you can use?
- What can you expect as a response?

200 OK

400 Bad Request...


## Functionality 

What can one do using the Stripe API?

As a Developer using this stripe API you can: 
- Check the balance on a credit card 


-------------------------------------------------------------------------------------------------------------------------------------------

### Balance 

- You can use the balance request to find out the available amount in credit card. 

`Get` operation is possible for only this request!

End-point for this operation: 

`{{baseUrl}}/v1/balance`

#### Response

Responses will return standard codes.

Response Code `200: OK `

`"object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ]
}`

#### Parameteres: 

`Parameter1` - This is when you should use it; type; Optional/Mandatory; do we have prefixed values; enter an example... 

