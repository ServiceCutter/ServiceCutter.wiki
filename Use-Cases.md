Use cases can be imported. They primarly describe the [[Semantic Proximity|CC-2 Semantic Proximity]] of a group of nanoentities.

They can also be marked as latency critical which when results in [[Latency|CC-5 Latency]]. (See use case searchArticles in the sample below.)

Use cases are defined by the nanoentities read and written. One challenge is how to model references to entities. We suggest to define a nanoentitity "xxIdentifier" for each entity and add this nanoentities to the _nanoentitiesRead_ if a reference needs to accessed or written. If fore example the Booking entity references an Article, the _createBooking_ use cases contains the _Article.articleIdentifier_ in its _nanoentitiesRead_ list. 

## Sample file

```json
{ 
"useCases": 
	[
		{	
			"name":"createCustomer",
			"nanoentitiesRead": [],
			"nanoentitiesWritten":["Customer.firstname","Customer.name","Customer.street","Customer.city","Customer.creditCard","Customer.accountNr"]
		},
		{	
			"name":"createBooking",
			"nanoentitiesRead": ["Article.price"],
			"nanoentitiesWritten":["Booking.bookingDate","Booking.paymentDate","Booking.totalPrice","Booking.bookingState"]
		},
		{	"name":"createArticle",
			"nanoentitiesRead": [],
			"nanoentitiesWritten":["Article.articleName", "Article.price", "Article.serial"]
		},
		{
			"name":"searchArticles",
			"nanoentitiesRead": ["Article.articleName", "Article.price", "Article.serial"],
			"nanoentitiesWritten":[],
			"isLatencyCritical":"true"
		},
		{
			"name":"payBooking",
			"nanoentitiesRead": ["Customer.creditCard", "Booking.bookingIdentifier", "Article.articleIdentifier"],
			"nanoentitiesWritten":["Booking.paymentDate", "Booking.bookingState"],
			"isLatencyCritical":"true"
		}
	]
}
```

JSON Schema to validate the file: [ServiceCutter/JSON_Schemas/2_userReps.json](https://github.com/ServiceCutter/ServiceCutter/blob/master/JSON_Schemas/2_userReps.json)

Online Validator: [www.jsonschemavalidator.net](http://www.jsonschemavalidator.net/)

## Relevant coupling criteria

* [[CC-2 Semantic Proximity]]
* [[CC-5 Latency]]