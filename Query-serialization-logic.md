The main functionality of Querydsl is to map a query model into an underlying query, execute it, and return the results. This page summarizes how and where the query transformation is defined for various modules.

The String based serializations (JPA, JDO and SQL) share common superclasses for the serialization logic
* Operation templates [Templates](https://github.com/querydsl/querydsl/blob/master/querydsl-core/src/main/java/com/querydsl/core/types/Templates.java)
* Serialization [SerializerBase](https://github.com/querydsl/querydsl/blob/master/querydsl-core/src/main/java/com/querydsl/core/support/SerializerBase.java)

other serialization logic (e.g. Lucene and Mongodb) are based on custom Expression visitors

### collections

String based serialization

* Operation templates [CollQueryTemplates](https://github.com/querydsl/querydsl/blob/master/querydsl-collections/src/main/java/com/querydsl/collections/CollQueryTemplates.java)
* Serialization [CollQuerySerializer](https://github.com/querydsl/querydsl/blob/master/querydsl-collections/src/main/java/com/querydsl/collections/CollQuerySerializer.java)

### hibernate-search

Lucene query serialization

* Serialization [SearchSerializer](https://github.com/querydsl/querydsl/blob/master/querydsl-hibernate-search/src/main/java/com/querydsl/hibernate/search/SearchSerializer.java)

### jdo

String based serialization into JDOQL

* Operation templates [JDOQLTemplates](https://github.com/querydsl/querydsl/blob/master/querydsl-jdo/src/main/java/com/querydsl/jdo/JDOQLTemplates.java)
* Serialization [JDOQLSerializer](https://github.com/querydsl/querydsl/blob/master/querydsl-jdo/src/main/java/com/querydsl/jdo/JDOQLSerializer.java)

### jpa

String based serialization into JPQL

* Operation templates [JPQLTemplates](https://github.com/querydsl/querydsl/blob/master/querydsl-jpa/src/main/java/com/querydsl/jpa/JPQLTemplates.java)
* Serialization [JPQLSerializer](https://github.com/querydsl/querydsl/blob/master/querydsl-jpa/src/main/java/com/querydsl/jpa/JPQLSerializer.java)

### lucene3

Serialization into Lucene 3 query

* Serialization [LuceneSerializer](https://github.com/querydsl/querydsl/blob/master/querydsl-lucene3/src/main/java/com/querydsl/lucene3/LuceneSerializer.java)

### lucene4

Serialization into Lucene 4 query

* Serialization [LuceneSerializer](https://github.com/querydsl/querydsl/blob/master/querydsl-lucene4/src/main/java/com/querydsl/lucene4/LuceneSerializer.java)

### mongodb

Serialization into Mongodb query

* Serialization [MongodbSerializer](https://github.com/querydsl/querydsl/blob/master/querydsl-mongodb/src/main/java/com/querydsl/mongodb/MongodbSerializer.java)

### sql

String based serialization into SQL

* Operation templates [SQLTemplates](https://github.com/querydsl/querydsl/blob/master/querydsl-sql/src/main/java/com/querydsl/sql/SQLTemplates.java)
* Serialization [SQLSerializer](https://github.com/querydsl/querydsl/blob/master/querydsl-sql/src/main/java/com/querydsl/sql/SQLSerializer.java)

SQL dialect specific customizations are in subclasses of SQLTemplates