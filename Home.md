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

Returns a ```PostResponse``` model and ```HttpStatusCode.OK```.

If the ```Product``` was added to the ```Cart```, ```PostResponse``` contains a value of true for Success.

Otherwise,  ```PostResponse``` contains a value of false for Success and a Message stating what went wrong (either the cart does not exist, the product does not exist, the product is already in the cart, or there was a problem saving to the database).

### Remove a Product from a Cart
```
DELETE /cart/{cartID:int}/{productID:int}
```

Returns a ```PostResponse``` model and ```HttpStatusCode.OK```.

If the ```Product``` was removed from the ```Cart```, ```PostResponse``` contains a value of true for Success.

Otherwise,  ```PostResponse``` contains a value of false for Success and a Message stating what went wrong (either the cart does not exist, the product does not exist, the product is not in the cart, or there was a problem saving to the database).

### Clear a Cart of All Products
```
DELETE /cart/{id:int}
```

Returns a ```PostResponse``` model and ```HttpStatusCode.OK```.

If the ```Cart``` exists, ```PostResponse``` contains a value of true for Success.

Otherwise,  ```PostResponse``` contains a value of false for Success and a Message stating what went wrong (the cart could not be found or the database could not be updated).

## Categories

### List All Categories
```
GET /category
```

Returns an ```Array[Category]``` with all of the categories in the database and ```HttpStatusCode.OK```.

## Orders

### List All Orders
```
GET /order/list
```

Returns an ```Array[Order]``` with all of the orders in the database and ```HttpStatusCode.OK```.

### List All Orders From a Customer
```
GET /order/list/{id:int}
```

Returns an ```Array[Order]``` with all of the orders from a customer in the database and ```HttpStatusCode.OK```.

### Create an Order
```
POST /order
Content: OrderRequest
```

Returns a ```PostResponse``` model and ```HttpStatusCode.OK```.

If the ```Order``` was successfully created, ```PostResponse``` contains a value of true for Success.

Otherwise,  ```PostResponse``` contains a value of false for Success and a Message stating what went wrong (the address was not found, the customer was not found, a product was not found, or there was a problem adding the order to the database).

## Products

### List All Products
```
GET /product
```

Returns an ```Array[Product]``` with all of the products in the database and ```HttpStatusCode.OK```.

### List All of the Products in a Category
```
GET /category/{id:int}
```

Returns ```HttpStatusCode.OK``` and an ```Array[Product]``` with all of the active products in the database with a category with matching ```id```.