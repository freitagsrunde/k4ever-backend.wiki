
`/products/`  
returns a list of all products
```
[
  {
    "id": 1,
    "name": "Mio Mate",
    "description": "Sooo lecker!",
    "price": "1.0",
    "deposit": "0.2",
    "barcode": "53987543849234",
    "typeid": [1,2],
  },
]
```

`/product/$id/`  
returns a single product with id $id
```
{
  "id": 1,
  "name": "Mio Mate",
  "description": "Sooo lecker!",
  "price": "1.0",
  "deposit": "0.2",
  "barcode": "53987543849234",
  "typeid": [1,2],
}
```

`/product/$id/image/`  
returns the preview image for the product with id $id

`/users/`
returns a list of all user accounts present on the system
```
[
  {
    "id": 1,
    "user_name": "markus",
    "display_name": "Markus Ressel",
  },
  {
    "id": 2,
    "user_name": "max",
    "display_name": "Max Rosin",
  },
  ...
]
```

`/user/$id/`  
returns a single user account with the id $id
```
{
  "id": 1,
  "user_name": "markus",
  "display_name": "Markus Ressel",
}
```

`/user/$id/profileimage/`  
returns the profile image of the user with id $id

`/user/$id/balance_history/`  
returns the balance history of the user with id $id
```
[
  {
    "id": 1,
    "amount": "-5",
    "date": "2012-04-23T18:25:43.511Z",
  },
]
```

`/user/$id/purchase_history/`  
returns a list of all purchase history items of the user with id $id
```
[
  {
    "id": 1,
    "products": [
      {
        "id": 1,
        "amount": "2",
        "price": "0.80",
        "deposit": "0.20",
      },
      {
        "id": 2,
        "amount": "1",
        "price": "1.00",
        "deposit": "0",
      },
    ],
    "date": "2012-04-23T18:25:43.511Z",
  },
  ...
]
```

`/account/`  
returns information about the account of the currently logged in user
```
{
  "id": 1,
  "display_name": "Markus Ressel",
  "user_name": "markus",
  "balance": "10.80",
}
```

`/account/profileimage/`  
returns the profile image of the currently logged in user

`/moneytransfer/`  
requests a money transfer from the specified user to another user. The sender has to be the currently logged in user, otherwise the request will fail.
```
{
  "from": "markus" // the server verifies if this matches the currently logged in user
  "to": "max"
  "amount": "5"
  "message": "Pizza!!!"
}
```
