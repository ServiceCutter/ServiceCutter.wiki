An entity–relationship model consists of data fields, entities and relationships. The data fields are imported as nanoentitites, the entities and relationships of type _composition_ as [[Identity & Lifecycle Commonality|CC-1 Identity & Lifecycle Commonality]] and relationships of type _aggegation_ as [[Semantic Proximity|CC-2 Semantic Proximity]].

## Sample Import

```bash
curl -i -H "Content-Type: application/json" -X POST http://localhost:8090/engine/import -d @erm.json
```

An example for an ERM file:

```json
{
  "name" : "Booking",
  "entities": [
    {
      "name": "Customer",
      "nanoentities": [
        {
          "name": "firstname"
        },
        {
          "name": "name"
        },
        {
          "name": "street"
        },
        {
          "name": "city"
        },
        {
          "name": "accountNr"
        },
        {
          "name": "creditCard"
        }
      ]
    },
    {
      "name": "Booking",
      "nanoentities": [
        {
          "name": "bookingDate"
        },
        {
          "name": "paymentDate"
        },
        {
          "name": "totalPrice"
        },
        {
          "name": "bookingState"
        }
      ]
    },
    {
      "name": "Article",
      "nanoentities": [
        {
          "name": "articleName"
        },
        {
          "name": "price"
        },
        {
          "name": "serial"
        }
      ]
    }
  ],
  "relations": [
    {
      "origin": "Booking",
      "destination": "Article",
      "type": "AGGREGATION"
    },
    {
      "origin": "Booking",
      "destination": "Customer",
      "type": "AGGREGATION"
    }
  ]
}
```

Relevant coupling criteria:
* [[CC-1 Identity & Lifecycle Commonality]]
* [[CC-2 Semantic Proximity]]