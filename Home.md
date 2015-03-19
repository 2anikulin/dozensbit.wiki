# About DozensBit
## What is it?
This is Java implementation of in-process search-cache. It designed for perform queries on big set of objects with unstructured attributes. It supports complex queries and may combine and intersect sets of objects very fast.
## The Problem definition
Imagine - you have set of structures with different number of attributes:<br>
User1 : {
  Name : John,
  Age : 32,
  City : Berlin
}

UserN : {
  Name : Ann,
  Gender : female,
  City : NY,
  HasChildren: true
}

And you need run this query:<br>
SEARCH User WHERE (City = NY OR City = Berlin) AND Gender = female

DozensBit cache able to handle it!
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