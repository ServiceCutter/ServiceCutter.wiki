TODO aggregate as defined in DDD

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