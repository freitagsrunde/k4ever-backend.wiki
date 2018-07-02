
`/products/`  
returns a list of all products

`/product/$id`  
returns a single product with id $id

`/product/$id/image/`  
returns the preview image for the product with id $id

`/accounts/`
returns a list of all user accounts present on the system
```
{[
  {
    "id": 1,
    "name": "markus",
  },
  {
    "id": 2,
    "name": "max",
  },
  ...
]}
```

`/account/1`  
returns a single account


`/account/1/profileimage`  

`/balance_history/`  

`/purchase_history/`  

`/moneytransfer/`  
request to transfer money from the owners account to another user
```
{
  "to": "max"
  "amount": "5"
  "message": "Pizza!!!"
}
```
