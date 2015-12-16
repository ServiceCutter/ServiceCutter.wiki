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

## Relevant coupling criteria

* [[CC-1 Identity & Lifecycle Commonality]]