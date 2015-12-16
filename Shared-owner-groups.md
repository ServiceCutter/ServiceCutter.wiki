Shared owner group represents a person, role or department that is responsible for a group of nanoentities.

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

JSON Schema to validate the file: [ServiceCutter/Samples/JSONSchema_2_user_representations.json](https://github.com/ServiceCutter/ServiceCutter/blob/master/Samples/JSONSchema_2_user_representations.json)

Online Validator: [www.jsonschemavalidator.net](http://www.jsonschemavalidator.net/)

## Relevant coupling criteria
* [[CC-3 Shared Owner]]

