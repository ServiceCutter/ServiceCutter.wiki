Use cases can be imported. They primarly describe the [[Semantic Proximity|CC-2 Semantic Proximity]] of a group of nanoentities.

They can also be marked as latency critical which when results in [[Latency|CC-5 Latency]]. (See use case searchArticles in the sample below.)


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
			"nanoentitiesRead": ["Customer.creditCard"],
			"nanoentitiesWritten":["Booking.paymentDate", "Booking.bookingState"]
		}
	]
}
```


## Relevant coupling criteria

* [[CC-2 Semantic Proximity]]
* [[CC-5 Latency]]