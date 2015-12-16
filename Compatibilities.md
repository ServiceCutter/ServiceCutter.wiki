TODO introduce

Keys:
* `contentVolatility`
* `structuralVolatility`
* `availability`
* `consistency`
* `storageSimilarity`
* `securityCriticality`

# Sample file

```json
{
   "compatibilities":{
      "availabilityCriticality":[
         {
            "characteristic":"Low",
            "nanoentities":[
               "Customer.firstname"
            ]
         },
         {
            "characteristic":"Critical",
            "nanoentities":[
               "Article.articleName",
               "Article.price",
               "Article.serial",
               "Customer.creditCard"
            ]
         }
      ]
   }
}
```


## Relevant coupling criteria

* [[CC-4 Structural Volatility]]
* [[CC-6 Consistency Criticality]]
* [[CC-7 Availability Criticality]]
* [[CC-8 Content Volatility]]
* [[CC-11 Storage Similarity]]
* [[CC-15 Security Criticality]]
