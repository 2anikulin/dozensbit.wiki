# About DozensBit
## What is it?
This is Java implementation of in-process search-cache. It designed for perform queries on big set of objects with unstructured attributes. It supports complex queries and may combine and intersect sets of objects very fast.
## The Problem definition
Imagine - you have set of structures with different number of attributes:<br>
&nbsp;&nbsp;**User0 : {**
  **Name : John,**
  **Age : 32,**
  **City : [Berlin, Dresden],**
**}**<br>
&nbsp;&nbsp;**User1 : {**
  **Name : Ann,**
  **Gender : female,**
  **City : NY,**
  **HasChildren: true**
**}**

And you need run this query:<br>
&nbsp;&nbsp;**SEARCH User WHERE (City = NY OR City = Berlin) AND Gender = female**

DozensBit cache able to handle it!
## Short example
```
Cache<String> cache = new IndexedCache<String>();

MultiValueMap attributes1 = new MultiValueMap();
attributes1.put("name", "john");
attributes1.put("age", "32");
attributes1.put("city", "berlin");
attributes1.put("city", "dresden");

cache.put("This is user #1", attributes1);

MultiValueMap attributes2 = new MultiValueMap();
attributes2.put("name", "ann");
attributes2.put("gender", "famale");
attributes2.put("city", "ny");

cache.put("This is user #2", attributes2);

cache.commit();

QueryBuilder builder = cache.createQuery();

QueryBuilder.Query query = builder
                .start("city", "ny")
                .or("city", "berlin")
                .and("gender", "female")
                .get();

List<String> result = cache.find(query);
```

## Where i can use it?
In area where needed to analyze millions of objects with different structure and low latency is very important.
## Why it fast?
It uses a binary indexes for search. And it doesn't have out-process object serialization / deserialization.
## What about schema?
Schema-less. You can use various set of attributes for each object
## What about traditional solution H2, PostgreSQL, etc?

## What about benchmark?

# Getting started
## Setting Up Maven
## Cache usage example