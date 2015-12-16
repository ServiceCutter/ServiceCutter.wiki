An aggregate is a pattern from Domain Driven Design. 

> An Aggregate is a group of associated objects which are considered as one unit with regard to data changes. 
>
> [Domain-Driven Design Quickly](http://www.infoq.com/minibooks/domain-driven-design-quickly)

Martin Fowler writes:

> Aggregates are the basic element of transfer of data storage - you request to load or save whole aggregates. Transactions should not cross aggregate boundaries.
>
> [DDD_Aggregate](http://martinfowler.com/bliki/DDD_Aggregate.html)

We map aggregates to [[Consistency Constraints|CC-9 Consistency Constraint]].

# Sample file

```json
{  
   "aggregates":[  
      {  
         "name":"BookingAggregate",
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

* [[CC-9 Consistency Constraint]]