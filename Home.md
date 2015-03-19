# About DozensBit
## What is it?
This is Java implementation of in-process search-cache. It designed for objects search by their attributes. It may combine and intersect sets of objects very fast.
## Short example
User1 : {
  Name : John,
  Age : 32,
  City : Berlin
}

UserN : {
  Name : Ann,
  Gender : female,
  City : NY
}

search User where (City = NY OR City = Berlin) AND Gender = femail

## Where i can use it?
In area where low latency is very important.
## Why it fast?
It use a binary indexes for searching. And it doesn't have out-process object serialization / deserialization.
## What about schema?
Schema-less.
## What about traditional solution H2, PostgreSQL, etc?

## What about benchmark?

# Getting started
## Setting Up Maven
## Cache usage example