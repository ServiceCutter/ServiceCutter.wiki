A security access group represents a group of nanoentities that can be accessed by a particular security role [[|Security Context|CC-14 Security Contextuality]].

# Sample file

```json
{
   "securityAccessGroups":[
      {
         "name":"adminAccess",
         "nanoentities":[
            "Article.articleName",
            "Article.price",
            "Article.serial"
         ]
      },
      {
         "name":"userAccess",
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

JSON Schema to validate the file: [ServiceCutter/JSON_Schemas/2_userReps.json](https://github.com/ServiceCutter/ServiceCutter/blob/master/JSON_Schemas/2_userReps.json)

Online Validator: [www.jsonschemavalidator.net](http://www.jsonschemavalidator.net/)

## Relevant coupling criteria

* [[CC-14 Security Contextuality]]