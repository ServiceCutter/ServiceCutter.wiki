

## Sample file

```json
{  
   "sharedOwnerGroups":[  
      {  
         "name":"voyageManager",
         "nanoentities":[  
            "Voyage.voyageNumber",
            "CarrierMovement.departureLocation",
            "CarrierMovement.arrivalLocation",
            "CarrierMovement.departureTime",
            "CarrierMovement.arrivalTime"
         ]
      },
      {  
         "name":"admin",
         "nanoentities":[  
            "Location.name",
            "Location.unLocode"
         ]
      }
   ]
}
```

## Relevant coupling criteria
* [[CC-3 Shared Owner]]

