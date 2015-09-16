# Attributes vs. Entities in Input Format

Hoi Michi

Han mer nomol chli Gedanke gmacht über Attribut vs. Entities:
Grundsätzlich glaubi wär de Asatz über Attribut spannender und zielführender. Begründig isch de Abschnitt usem InfoQ Artikel une. 
Ich befürchte wenn mer mit Entities schaffed, dass mer üs vo Afang a Igrenzend und eigentlich di falsche Informatione verarbeitet.
De Asatz mit Entities het aber einige Vorteil:
Es vereifacht üsi Problemstellig dütlich, was nöd schade chan :-).
Mer werded also schneller zu spannendere quality attributes cho als wen mer zersch viel Zyt mit Beziehige zwüsche Attribute verlüred.
Usability isch besser, mer chönd UML Diagramm ähnlichi Representatione als Input neh.
Ich chan mir vorstelle en Asatz zgoh wo du vorgschlage hesch, dass mer Entity boundaries und Beziehige eifach nöd stark gwichtet. Trotzdem wür ich d Option gern offe loh spöter uf Attribut-Ebeni z wechsle. Ich befürchte das Entities und ihri Beziehige e Verallgemeinerig sind wo Informatione verlore gönd wo mir bruche werded.

Artikel:

Services should be loosely coupled

When defining service boundaries within a system, Dahan suggests attempting to minimize the coupling between services. Microservices do not have to be built around aggregates or even entities but around their attributes. In other words, an entity’s boundary is not necessarily a service’s boundary. He gives as example Amazon’s approach to building a web page for a product. Amazon uses dozens of microservices serving up small widgets that are composed to create the product’s page. One such widget may contain the title of the book, another the price, another the link to reviews, etc. They all refer to the same book, but the microservices are not built around the entity Book but rather its attributes, all sharing the same identifier. The microservice can have ownership of a simple columnar database containing the identifier and the respective attribute’s value. Such an approach lowers the coupling to a minimum but leads to an increased number of microservices and the problems associated with their management. Dahan does not see any problem for services keeping their data in the same shared database as long as each service has its own schema.

This approach is possible for attributes that have no other relationship than belonging to the same entity, so they would never require a joined operation applied to them. If modifying the value of one attribute involves changing the value of another, then those two attributes should fall under the responsibility of the same service.

Also, it is possible for a service to operate on attributes belonging to different entities, if the operations on them are directly related.

http://www.infoq.com/news/2015/02/service-boundaries-healthcare