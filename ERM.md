An entity–relationship model consists of data fields, entities and relationships. The data fields are imported as nanoentitites, the entities and relationships of type _composition_/_inheritance_ as [[Identity & Lifecycle Commonality|CC-1 Identity & Lifecycle Commonality]] and relationships of type _aggegation_ as [[Semantic Proximity|CC-2 Semantic Proximity]].

ERM Element | Service Cutter Element
------- | -----
Field | Nanoentity
Entity, Inheritance, Composition | A group of nanoentities sharing an [[Identity & Lifecycle|CC-1 Identity & Lifecycle Commonality]]
Aggregation | Nanoentities with a [[Semantic Proximity|CC-2 Semantic Proximity]]

Relationship type keys to be used in the import file:
* `INHERITANCE`
* `AGGREGATION`
* `COMPOSITION`

TODO: entity-erweiterung durch inheritance und composition beschreiben.

## Sample file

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

JSON Schema to validate the file: [ServiceCutter/Samples/JSONSchema_1_model.json](https://raw.githubusercontent.com/ServiceCutter/ServiceCutter/master/Samples/JSONSchema_1_model.json)

## Relevant coupling criteria

* [[CC-1 Identity & Lifecycle Commonality]]
* [[CC-2 Semantic Proximity]]