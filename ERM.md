An entity–relationship model consists of data fields, entities and relationships. The data fields are imported as nanoentitites, the entities and relationships of type _composition_/_inheritance_ as [[Identity & Lifecycle Commonality|CC-1 Identity & Lifecycle Commonality]] and relationships of type _aggregation_ as [[Semantic Proximity|CC-2 Semantic Proximity]].

ERM Element | Service Cutter Element
------- | -----
Field | Nanoentity
Entity, Inheritance, Composition | A group of nanoentities sharing an [[Identity & Lifecycle|CC-1 Identity & Lifecycle Commonality]]
Aggregation | Nanoentities with a [[Semantic Proximity|CC-2 Semantic Proximity]]

Relationship type keys to be used in the import file:
* `INHERITANCE`
* `AGGREGATION`
* `COMPOSITION`

_Please note: The Service Cutter considers entities connected with an inheritance or a composition to have one [[Identity & Lifecycle|CC-1 Identity & Lifecycle Commonality]]. Example: Booking inherits from Transaction and has a composition to BookingItem. All three entities are coupled into a single lifecycle in the Service Cutter._

## Sample file

```json
{
   "name":"Booking",
   "entities":[
      {
         "name":"Customer",
         "nanoentities":[
            "firstname",
            "name",
            "street",
            "city",
            "accountNr",
            "creditCard"
         ]
      },
      {
         "name":"Booking",
         "nanoentities":[
            "bookingDate",
            "paymentDate",
            "totalPrice",
            "bookingState"
         ]
      },
      {
         "name":"Article",
         "nanoentities":[
            "articleName",
            "price",
            "serial"
         ]
      }
   ],
   "relations":[
      {
         "origin":"Booking",
         "destination":"Article",
         "type":"AGGREGATION"
      },
      {
         "origin":"Booking",
         "destination":"Customer",
         "type":"AGGREGATION"
      }
   ]
}
```

JSON Schema to validate the file: [ServiceCutter/Samples/JSONSchema_1_model.json](https://github.com/ServiceCutter/ServiceCutter/blob/master/Samples/JSONSchema_1_model.json)

Online Validator: [www.jsonschemavalidator.net](http://www.jsonschemavalidator.net/)

## Relevant coupling criteria

* [[CC-1 Identity & Lifecycle Commonality]]
* [[CC-2 Semantic Proximity]]