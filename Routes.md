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
**Notes** 
1) You can update an existing collection by POSTing the body on ``/api/v1/insert`` with an existing collection id.
2) If you update an existing collection with an existing collection id you dont need to provide the whole body, only the parts you want to update. - The timestamp will be updated automatically. An example would be:
```
    {
        "name":"data",
        "id":"newCollectionID",
        "body": {
            "balance": 2000
        }
    }
```