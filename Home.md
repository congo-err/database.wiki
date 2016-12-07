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
GET account/{id}
```
Returns ```HttpStatusCode.OK``` and ```Account``` if ```Account``` with ```id``` exists.
Otherwise, ```HttpStatusCode.NotFound``` and ```ErrorMessage```.

## ErrorMessage

ErrorMessage object:
```
{
  Message: string
}
```
