The entity is a pattern from Domain Driven Design.

> Some objects are not defined primarily by their attributes.
> They represent a thread of identity that runs through time
> and often across distinct representations.
>
> E. Evans. Domain-Driven Design: Tackling Complexity in the Heart of Software

We map entities to [[Identity & Lifecycle Commonality|CC-1 Identity & Lifecycle Commonality]].

# Sample file

```json
{  
   "entities":[  
      {  
         "name":"Booking",
         "nanoentities":[  
            "Booking.bookingDate",
            "Booking.paymentDate",
            "Booking.totalPrice",
            "Booking.bookingState"
         ]
      }
   ]
}
```

JSON Schema to validate the file: [ServiceCutter/Samples/JSONSchema_2_user_representations.json](https://github.com/ServiceCutter/ServiceCutter/blob/master/Samples/JSONSchema_2_user_representations.json)

Online Validator: [www.jsonschemavalidator.net](http://www.jsonschemavalidator.net/)

## Relevant coupling criteria

* [[CC-1 Identity & Lifecycle Commonality]]