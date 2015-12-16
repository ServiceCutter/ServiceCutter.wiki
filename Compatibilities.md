Compatibilities can be used to import all coupling criteria of type "Compatability".

The keys are:
* `contentVolatility` for [[Content Volatility|CC-8 Content Volatility]]
* `structuralVolatility` for [[Structural Volatility|CC-4 Structural Volatility]]
* `availabilityCriticality` for [[Availability Criticality|CC-7 Availability Criticality]] (used in the sample below)
* `consistencyCriticality` for [[Consistency Criticality|CC-6 Consistency Criticality]]
* `storageSimilarity` for [[Storage Similarity|CC-11 Storage Similarity]]
* `securityCriticality` for [[Security Criticality|CC-15 Security Criticality]]

The available characteristics are available on the cards of the correspoding coupling criterion. When no characteristic is imported, the default value is used.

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

JSON Schema to validate the file: [ServiceCutter/Samples/JSONSchema_2_user_representations.json](https://github.com/ServiceCutter/ServiceCutter/blob/master/Samples/JSONSchema_2_user_representations.json)

Online Validator: [www.jsonschemavalidator.net](http://www.jsonschemavalidator.net/)

## Relevant coupling criteria

* [[CC-4 Structural Volatility]]
* [[CC-6 Consistency Criticality]]
* [[CC-7 Availability Criticality]]
* [[CC-8 Content Volatility]]
* [[CC-11 Storage Similarity]]
* [[CC-15 Security Criticality]]
