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

<br>

## CRUD Operations: Creating Objects
<p>db.collection.insertOne()</p>
<p>db.collection.insertMany()</p>

### Commands Used for Creating Objects
1. Connect MongoDB Atlas
```
mongo "mongodb://<url for mongoDB Atlas>" --username <username> --password <password>
```
<br>

2. db connection to atlas 
```
db
```
<br>

3. list of available DB
```
show dbs
```
<br>

4. Create DB
> ```
> USE sqlauthoritiesNew
> ```
> uncaught error because we should use lowercase
> <br>

> ```
> use sqlauthoritiesNew
> ```
> switched to db sqlauthoritiesNew
> <br>

> ```
> show dbs
> ```
> sqlauthoritiesNew is not shown because we have just created the database and not created the collection
> <br>

> ```
> db
> ```
> It will display sqlauthoritiesNew because it will remain in the transit phase or in memory till we create our collection or exit out
> <br>

5. creating a collection
```
db.createCollection("newusers")
```
<br>

6. To display all collection in database
```
show collections
```
<br>

7. insert data into Db
```
db.newusers.insertOne(
{...}
)
```
acknowledge -> related to write concern of replica set
<br>

8. To display all the collection content
```
db.newusers.find({})
```
or
```
db.newusers.find()
```
<br>

9. organized format to diaplay
```
db.newusers.find().pretty()
```
<br>

10. insert multiple document data into Db
```
db.newusers.insertMany(
[
   {...},
   {...},
   {...}
])
```

<br>

## CRUD Operations: Retrieving Objects
find operator accepts two parameter
* query
* projection

### Query and Query Operator
Find method supports many different query operators to filter data
* Comparison
* Logical
* Element
* Evaluation
* Geospatial
* Array
* Bitwise

[MongoDB Query and Query Operator](https://www.mongodb.com/docs/manual/reference/operator/query/)

<br>

### Query Projection
Specifies the fields to return in the documents that match the query filter. Projection means which field we are going to return in the result.
- 1 or true: include the field
- 0 or false: exclude the field

_id need not be specified. It is always included in the result.