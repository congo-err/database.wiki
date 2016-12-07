### Accounts
Account:
```
{
  AccountID: int
  Username: string
  Role: ["admin", "customer"]
}
```

### Address
Address:
```
{
  AddressID: int
  Street: string
  City: string
  State: string
  Zip: string
}
```

### Carts
Cart:
```
{
  Customer: Customer
  Products: Array[Product]
}
```

### Categories
Category:
```
{
  CategoryID: int
  Name: string
}
```

### Customers
Customer:
```
{
  CustomerID: int
  Name: string
  Account: Account
  Address: Address
}
```

### Products
Product:
```
{
  ProductID: int
  Name: string
  Description: string
  Price: decimal
  ImagePath: string
  Category: Category
}

### Miscellaneous Models

ErrorMessage:
```
{
  Message: string
}
```

TryLoginRequest:
```
{
  Username: string
  Password: string
}
```

TryLoginResponse:
```
{
  Success: boolean
  [Message: string]
  [Account: Account]
}
```
```