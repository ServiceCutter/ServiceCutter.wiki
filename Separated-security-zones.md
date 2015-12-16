Separated security zones represent groups of nanoentities that should not be combined into a common service. They are represented as [[Security Constraints|CC-16 Security Constraint]].

# Sample file

```json
{
   "separatedSecurityZones":[
      {
         "name":"Personally identifiable information",
         "nanoentities":[
            "AccountOwner.address",
            "NaturalPerson.name",
            "Company.companyName"
         ]
      },
      {
         "name":"AccountData",
         "nanoentities":[
            "Account.number"
         ]
      }
   ]
}
```

JSON Schema to validate the file: [ServiceCutter/Samples/JSONSchema_2_user_representations.json](https://github.com/ServiceCutter/ServiceCutter/blob/master/Samples/JSONSchema_2_user_representations.json)

Online Validator: [www.jsonschemavalidator.net](http://www.jsonschemavalidator.net/)

## Relevant coupling criteria

* [[CC-16 Security Constraint]]
