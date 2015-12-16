A predefined service represents a service that already exists and and therefore is harder or impossible to change.

# Sample file

```json
{
   "predefinedServices":[
      {
         "name":"CRM",
         "nanoentities":[
            "Customer.firstname",
            "Customer.name",
            "Customer.street",
            "Customer.city",
            "Customer.creditCard",
            "Customer.accountNr"
         ]
      }
   ]
}
```


## Relevant coupling criteria

* [[CC-12 Predefined Service Constraint]]
