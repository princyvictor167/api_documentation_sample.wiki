Hi, this is the technical writing portfolio of Princy Victor.

# Sample Stripe API Documentation

## Stripe API
Stripe is a popular payment processing API that offers a set of REST APIs to help businesses accept payments, manage billing and subscriptions, send payouts, etc. 

## Connect to the Stripe API
To connect to the Stripe API, you need to use the base URL: https://api.stripe.com. You also need to register a Stripe account on stripe.com to get full access.

## Authenticate Stripe API
To authenticate requests, you can use the API keys that are managed using the [Stripe Dashboard](https://dashboard.stripe.com/login?redirect=/apikeys).

## Functionalities of Stripe API
Using Stripe API, you can:
* Check the credit card balance
* Recharge the credit card
* Retrieve transaction details

Note that this sample documentation considers only one functionality: Check the credit card balance

## Balance Functionality
Using this functionality, you can check the current balance on a credit card. 

* Type of operation: `GET`
* End-point for this operation: `{{baseUrl}}/v1/balance`

Responses:

`Response Code 200:OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "eur"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "eur"
            }
        ]
    }
}`


