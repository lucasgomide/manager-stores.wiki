### Creating a new POS.

- **Request**
```bash
curl -X POST \
  https://manager-stores.herokuapp.com/graphql \
  -H 'Cache-Control: no-cache' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'query=mutation%20%7BcreatePDV(tradingName%3A%20%22da%22%2C%20ownerName%3A%20%22dasda%22%2C%20document%3A%20%2222%22%2C%20address%3A%20%7Bcoordinates%3A%20%5B12%2C23%5D%7D%2C%20coverageArea%3A%20%7Bcoordinates%3A%20%5B%5B%5B%5B123%2C%20123%5D%5D%5D%5D%7D)%7Bdocument%20address%7Bid%20coordinates%7D%7D%7D'
```

- **Payload decoded**

```graphql
mutation {
  createPDV(
    tradingName: "Star Wars"
    ownerName: "Solo"
    document: "D2R2"
    address: { coordinates: [12, 23] }
    coverageArea: { coordinates: [[[[123, 123]]]] }
  ) {
    document
    address {
      id
      coordinates
    }
  }
}
```

- **Response body**

```json
{
  "data": {
    "createPDV": {
      "document": "22",
      "address": { "id": "QWRkcmVzcy01NA==", "coordinates": [12.0, 23.0] }
    }
  }
}
```

### Find a specific POS one

- **Request**

```bash
curl -X GET \
  'https://manager-stores.herokuapp.com/graphql?query=%7BgetPDV(id%3A%2011)%7BownerName%7D%7D'
```

- **Response body**

```json
{
  "data": {
    "getPDV": {
      "ownerName": "Rai da Silva"
    }
  }
}
```

### The closest POS with coverage

- **Request**

```bash
curl -X GET \
  'https://manager-stores.herokuapp.com/graphql?query=%7BsearchClosestPDV(lng%3A%20-43.36556%2C%20lat%3A%20-22.99669)%7Baddress%7Btype%20coordinates%7D%20ownerName%7D%7D'
```

- **Response body**

```json
{
  "data": {
    "searchClosestPDV": {
      "address": {
        "type": "Point",
        "coordinates": [-43.35029, -22.957369]
      },
      "ownerName": "Daniel Henrique"
    }
  }
}
```