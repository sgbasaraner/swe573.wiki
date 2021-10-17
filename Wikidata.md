# Wikidata

[Wikidata](www.wikidata.org) is a member of the [Wikimedia Foundation](https://en.wikipedia.org/wiki/Wikimedia_Foundation) that deals with structured data.

According to their own definition on Wikidata homepage, it's a "free and open knowledge base that can be read and edited by both humans and machines" and it acts as "central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wiktionary, Wikisource, and others".

## Wikidata API

Instructions to get started on the Wikidata API can be found [here](https://www.wikidata.org/wiki/Wikidata:Data_access).

The API focuses mostly on data retrieval and offers several ways to retrieve data.

**Linked Data Interface** is probably the most straightforward way to access Wikidata data, since it only requires us to know the ID of the entity we need to retrieve. It offers several ways to return the data and defaults to HTTP when accessed from browsers directly. The users of the API can specify the output format via [HTTP Access header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept) or adding suffixes to the URI such as .json or .rdf.

For more complex queries, Wikidata also offers a **[SPARQL](https://en.wikipedia.org/wiki/SPARQL) [API](https://query.wikidata.org/)**, which supports more advanced, relational DBesque features such as JOINs and AGGREGATEs, which is very neat.

If you want to go further than just data retrieval and if you have WRITE access, you can also use the [MediaWiki API](https://www.wikidata.org/w/api.php) for all sorts of tasks, ranging from data retrieval, user management, moderation etc.

