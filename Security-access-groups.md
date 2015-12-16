A security access group represents a group of nanoentities that share a common [[|Security Context|CC-14 Security Contextuality]].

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

JSON Schema to validate the file: [ServiceCutter/Samples/JSONSchema_2_user_representations.json](https://github.com/ServiceCutter/ServiceCutter/blob/master/Samples/JSONSchema_2_user_representations.json)

Online Validator: [www.jsonschemavalidator.net](http://www.jsonschemavalidator.net/)

## Relevant coupling criteria

* [[CC-14 Security Contextuality]]