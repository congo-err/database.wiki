# URI Reference

## Accounts

Account Object:
```
{
  AccountID: int
  Username: string
  Role: ["admin", "customer"]
}
```

### Get a Single Account
```
GET /account/{id}
```

Returns ```HttpStatusCode.OK``` and ```Account``` if ```Account``` with ```id``` exists.

Otherwise, ```HttpStatusCode.NotFound``` and ```ErrorMessage```.

### Try to Login
```
POST /account/try-login
Content: TryLoginRequest
```

Returns ```HttpStatusCode.OK``` and a ```TryLoginResponse``` object with either a ```Message``` or ```Account```.

If the provided Username does not match any ```Account```s in the database, or the Username/Password pair does not match, a Message is returned and Success is ```false```.

Otherwise, an ```Acccount``` is returned and Success is ```true```.

## Addresses

Address object:
```
{
  AddressID: int
  Street: string
  City: string
  State: string
  Zip: string
}
```

## Carts

Cart object:
```
{
  Customer: Customer
  Products: Array[Product]
}
```

### Get a Cart
```
GET /cart/{id}
```

Returns the ```Cart``` object with the associated ```id``` and ```HttpStatusCode.OK```.

If a ```Cart``` with that ```id``` cannot be found, an ```ErrorMessage``` object and ```HttpStatusCode.NotFound``` is returned.

## Categories

Category object:
```
{
  CategoryID: int
  Name: string
}
```

## Customers

Customer object:
```
{
  CustomerID: int
  Name: string
  Account: Account
  Address: Address
}
```

## Products

Product object:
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

## Miscellaneous Models

ErrorMessage object:
```
{
  Message: string
}
```

TryLoginRequest object:
```
{
  Username: string
  Password: string
}
```

TryLoginResponse object:
```
{
  Success: boolean
  [Message: string]
  [Account: Account]
}
```