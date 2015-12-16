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


## Relevant coupling criteria

* [[CC-14 Security Contextuality]]