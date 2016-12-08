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

CartProduct:
```
{
  CartID: int
  ProductID: int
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

### Orders
Order:
```
{
  OrderID: int
  Customer: Customer
  Address: Address
  StripeID: string
  OrderDate: DateTime
  Products: Array[Product]
}
```

OrderRequest:
```
{
  CustomerID: int
  AddressID: int
  StripeID: string
  ProductIDs: Array[int]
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
```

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

PostResponse
```
{
  Success: boolean
  [Message: string]
}
```