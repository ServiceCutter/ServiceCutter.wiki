An aggregate is a pattern from Domain Driven Design. 

"An Aggregate is a group of associated objects which are considered as one unit with regard to data changes." (quote from "[Domain-Driven Design Quickly](http://www.infoq.com/minibooks/domain-driven-design-quickly)"

* Martin Fowler on [Aggregates](http://martinfowler.com/bliki/DDD_Aggregate.html)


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

## Relevant coupling criteria

* [[CC-9 Consistency Constraint]]