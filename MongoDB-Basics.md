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

<br>

### Read Concern
Allows to control the consistency and isolation properties of the data read from replica sets and replica set shards
- Local: the query returns data from the instance with no guarantee that the data has been written to a majority of the replica set members. The data which we are reading might be rolled back in future. It is default when we are reading from the primary replica set.
- Available: the query returns data from the instance with no guarantee that the data has been written to a majority of the replica set members. The data which we are reading might be rolled back in future. It is default when we are reading from the secondary replica set.
- Majority: It is default for all the fixed operators if you don not specify any read concerns.
- Linearizable: The query returns data that reflects all successful majority-acknowledged writes that completed to the start of the read operation.
- snapshot: This read concern is for use with multi-document transactions. If the transaction is not part of a casually consistent session, upon transaction commit with write concerned majority, the transaction operations are guaranteed to have read from a snapshot of majority-committed data.

### Commands used for Retrieving Data
* Retrieve all the data from the collection which is displayed without order
```
db.movies.find({})
```
* Retrieve all the data from the collection which is displayed with order
```
db.movies.find({}).pretty()
```
* Retrieve only the document whose runtime is 11
```
db.movies.find({runtime:11}).pretty()
```
* Retrieve only the document whose runtime is 11 and limit the document to 3
```
db.movies.find({runtime:11}).pretty().limit(3)
```
* Retrieve only the document whose runtime is 11 and projection to 3 field(only we want see 3 field)
```
db.movies.find({runtime:11},{runtime:1,title:1,_id:0}).pretty().limit(3)
```
* Retrieve only the document whose runtime is 11 and projection to 3 field. By default _id is included even though we have not specified
```
db.movies.find({runtime:11},{runtime:1,title:1}).pretty().limit(3)
```
* Retrieve only the document whose runtime is 11 and projection to 5 document. Sort in ascending order of title
```
db.movies.find({runtime:{$eq:11}},{runtime:1,title:1,_id:0}).pretty().limit(5).sort({title:1})
```
* Retrieve only the document whose runtime is 11 and projection to 5 document. Sort in descending order of title
```
db.movies.find({runtime:{$eq:11}},{runtime:1,title:1,_id:0}).pretty().limit(5).sort({title:-1})
```
* Retrieve only the document whose runtime is 11 and projection to 5 document. Sort in descending order of title with read concern
```
db.movies.find({runtime:{$eq:11}},{runtime:1,title:1,_id:0}).pretty().limit(5).sort({title:-1}).readConcern("majority")
```
* Retrieve only the document whose runtime is 11 and projection to 5 document. Sort in descending order of title with read concern and with time limit
```
db.movies.find({runtime:{$eq:11}},{runtime:1,title:1,_id:0}).pretty().limit(5).sort({title:-1}).readConcern("linearizable").maxTimeMS(10000)
```

<br>

## CRUD Operations: Updating and Deleting Objects

### Write Concern
Level of acknowledgement requested from MongoDB for write operations
* w:1-Ack from primary
* w:0- Noack
* w:(n)-Primary+(n-1)secondary
* w:majority
* wtimeout:Time limit to prevent writw operations from mblocking indefinitely 

### Update Operartion
* db.collection.updateOne()
* db.collection.updateMany()
* db.collection.replaceOnce()

Important note on Update Operation
- Atomic on the level of a single document
- _id field cannot be replaced with different value
- $set creates field if not already existing 

upsert:true
- update on match of filter
- insert no match of filter

### Command for Updating document
- Fetch the document based on the required critiria
```
db.movies.find({runtime:{$eq:11}},{runtime:1,title:1,_id:0}).pretty().limit(5).sort({title:-1})
```
- Update the title from old crocodile to new crocodile
```
db.movies.updateOne(
   {title:{$eq:"The old crocodile"}},
   {
       $set:{title:"The new crocodile"}
   }
)
```
- Update the title from old crocodile to new crocodile and also updating the year
```
db.movies.updateOne(
   {title:{$eq:"The old crocodile"}},
   {
       $set:{title:"The new crocodile",year:2022}
   }
)
```
<br>

Update many
- to find number of document whose year is 1988
```
db.movies.find({year:{$eq:1988}}).count()
```
- to find number of document whose year is 2025
```
db.movies.find({year:{$eq:2025}}).count()
```
- To update all the document whose is 1988 to 2025
```
db.movies.updateMany(
   {year:{$eq:1988}},
   {
       $set:{"year":2025}
   }
)
```
- To update all the document whose is 1988 to 2025 and by using upsert
```
db.movies.updateMany(
   {year:{$eq:1988}},
   {
       $set:{"year":2025}
   },
   {upsert:true}
)
```
- To update all the document whose is 1988 to 2025 and by using upsert, write concern
```
db.movies.updateMany(
   {runtime:{$eq:1122}},
   {
       $set:{"title": "My Super Funny Title,"year":2020, "awards.wins":9}
   },
   {upsert:true, w:"majority", wtimeout:1000}
)
```
- ReplaceOne : replaces entire document
```
db.movies.replaceOne(
   {runtime:{$eq:1122}},
   {
       {runtime:1122, "NoTitle": "REplace One Example", "NEw year":2020, "awards.losts":5}
   }
)
```

### Delete Operation
- All write operations in MongoDB are atomic on the level of a single document
- Delete does not indexes

### Command for Delete Operation
- delete the document where runtime is 25
```
db.mnovies.deleteOne({runtime:25})
```
- delete the all document where runtime is 25
```
db.mnovies.deleteMany({runtime:25})
```
- remove the document where runtime is 35. It has two parameter. 2nd parameter tells us that remove single document from a collection
```
db.mnovies.remove({runtime:35},true)
```
- remove all the document where runtime is 35
```
db.mnovies.remove({runtime:35})
```
- remove all the document from the collection
```
db.mnovies.remove({})
```