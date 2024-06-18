# Overview
<p>No SQL -> Not only SQL</p>
<p>CAP Theorem is used in NOSQL.</p>
<p>CAP - Consistency, Availability, Partition Tolerance</p>
<br>

## Types of NoSQL Databases:
1. Relational Database: Oracle, MySQL, Postgres, SQL Server, Maria DB
2. Document Database: MongoDB, Couch DB
3. Key-value database: Redis, DynamoDB
4. Wide-Column stores: Cassandra, HBase
5. Graph Database: Neo4j, Janus Graph
<br>

## Why use MongoDB?
* Open source and free -> cloud DB Atlas
* Document database -> uses JSON/BSON
* High performance
* Rich query language
* High availability
* Horizontal scalability
* Multiple storage engine
<br>

## SQL Term vs MongoDB Term
| SQL Term   | MongoDB Term       |
|------------|--------------------|
|Database    |Database            |
|Table       |Collection          |
|Row         |JSON/BSON document  |
|Column      |Field               |
|index       |index               |

<br> 

## JSON 3 key components
1. key-value pair
2. embedding JSON object (nested JSON)
3. Array

<br>

## JSON vs BSON
<p>JSON -> JavaScript Object Notation (human and machine)</p>
<p>BSON -> Binary JSON (machine)</p>

<br>

# CRUD(Create Read Update Delete)
## CRUD Overview
<p>C - Create or insert -> db.collection.insertOne()</p>
<p>R - Read or find -> db.collection.find()</p>
<p>U - Update -> db.collection.updateOne()</p>
<p>D - Delete -> db.collection.deleteOne()</p>
