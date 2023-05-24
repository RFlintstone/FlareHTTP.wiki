## Routes

> **Note**
> Some GET requests might change to POST later on. 

### [GET] Views
Homepage: `/`

### [GET] Test
Ping: `/api/v1/ping`

### [GET] Fetch
Fetch all data: `/api/v1/fetch`

Fetch by collection id: `/api/v1/fetch/NL30INGB5361965189/first_name`

Fetch by operator: `/api/v1/fetch/first_name/==/John`

### [POST] Insert
Insert data: `/api/v1/insert`
with JSON body:
    
```
    {
        "name":"data",
        "id":"newCollectionID",
        "body": {
            "first_name": "a_first_name",
            "last_name": "a_last_name",
            "age": 101,
            "email": "an_email",
            "iban": "an_iban_number",
            "pin": 1234,
            "balance": 3000
        }
    }
```
**Note** You can update an existing collection by POSTing the body on ``/api/v1/insert`` with an existing collection id. 