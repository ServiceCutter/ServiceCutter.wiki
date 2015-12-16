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


## Relevant coupling criteria

* [[CC-16 Security Constraint]]
