The following questionnaire is based on the coupling criteria and aims to fulfill the
principles of good service decomposition. 

In a good decomposition solution, the answer to all those questions should be yes.

1. Does the service cut comply all constraint criteria?
2. Does the service cut combine as few nanoentities with diverging characteristics into one service as possible?
3. Does each service depends on as few nanoentities of other services as possible? A use case should cross as few service boundaries as possible.
4. Are the nanoentities that are part of a published language between services suitable for intra service communication?
5. Is the coupling between services similar? It is not the size of services that requires homogeneity within the system but the amount of published language between services.
6. Are there not too many services? This is called the nanoservice antipattern [[REF]](http://arnon.me/2014/03/services-microservices-nanoservices/).
7. Are there not too few services? This is a monolithic architecture. 

These questions form a checklist to validate a service cut suggested by the Service Cutter.