# URI Reference

## Accounts

### Get a Single Account
```
GET /account/{id:int}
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

## Carts

### Get a Cart
```
GET /cart/{id:int}
```

Returns the ```Cart``` object with the associated ```id``` and ```HttpStatusCode.OK```.

If a ```Cart``` with that ```id``` cannot be found, an ```ErrorMessage``` object and ```HttpStatusCode.NotFound``` is returned.

### Add a Product to a Cart
```
POST /cart
Content: CartProduct
```

Returns a ```PostResponse``` model.

If the ```Product``` was added to the ```Cart```, ```PostResponse``` contains ```HttpStatusCode.OK``` and has a value of true for Success.

Otherwise, ```HttpStatusCode.NotAcceptable``` is returned and ```PostResponse``` contains a value of true for Success and a Message stating what went wrong (either the cart does not exist, the product does not exist, or there was a problem saving to the database).

## Categories

### List All Categories
```
GET /category
```

Returns an ```Array[Category]``` with all of the categories in the database and ```HttpStatusCode.OK```.