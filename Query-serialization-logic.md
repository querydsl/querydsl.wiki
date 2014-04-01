The main functionality of Querydsl is to map a query model into an underlying query, execute it, and return the results. This page summarizes how and where the query transformation is defined for various modules.

The String based serializations (JPA, JDO and SQL) share common superclasses for the serialization logic
* Operation templates [Templates](https://github.com/mysema/querydsl/blob/master/querydsl-core/src/main/java/com/mysema/query/types/Templates.java)
* Serialization [SerializerBase](https://github.com/mysema/querydsl/blob/master/querydsl-core/src/main/java/com/mysema/query/support/SerializerBase.java)

other serialization logic (e.g. Lucene and Mongodb) are based on custom Expression visitors

### collections

String based serialization

* Operation templates [CollQueryTemplates](https://github.com/mysema/querydsl/blob/master/querydsl-collections/src/main/java/com/mysema/query/collections/CollQueryTemplates.java)
* Serialization [CollQuerySerializer](https://github.com/mysema/querydsl/blob/master/querydsl-collections/src/main/java/com/mysema/query/collections/CollQuerySerializer.java)

### hibernate-search

Lucene query serialization

* Serialization [SearchSerializer](https://github.com/mysema/querydsl/blob/master/querydsl-hibernate-search/src/main/java/com/mysema/query/hibernate/search/SearchSerializer.java)

### jdo

String based serialization into JDOQL

* Operation templates [JDOQLTemplates](https://github.com/mysema/querydsl/blob/master/querydsl-jdo/src/main/java/com/mysema/query/jdo/JDOQLTemplates.java)
* Serialization [JDOQLSerializer](https://github.com/mysema/querydsl/blob/master/querydsl-jdo/src/main/java/com/mysema/query/jdo/JDOQLSerializer.java)

### jpa

String based serialization into JPQL

* Operation templates [JPQLTemplates](https://github.com/mysema/querydsl/blob/master/querydsl-jpa/src/main/java/com/mysema/query/jpa/JPQLTemplates.java)
* Serialization [JPQLSerializer](https://github.com/mysema/querydsl/blob/master/querydsl-jpa/src/main/java/com/mysema/query/jpa/JPQLSerializer.java)

### lucene3

Serialization into Lucene 3 query

* Serialization [LuceneSerializer](https://github.com/mysema/querydsl/blob/master/querydsl-lucene3/src/main/java/com/mysema/query/lucene/LuceneSerializer.java)

### lucene4

Serialization into Lucene 4 query

* Serialization [LuceneSerializer](https://github.com/mysema/querydsl/blob/master/querydsl-lucene4/src/main/java/com/mysema/query/lucene/LuceneSerializer.java)

### mongodb

Serialization into Mongodb query

* Serialization [MongodbSerializer](https://github.com/mysema/querydsl/blob/master/querydsl-mongodb/src/main/java/com/mysema/query/mongodb/MongodbSerializer.java)

### sql

String based serialization into SQL

* Operation templates [SQLTemplates](https://github.com/mysema/querydsl/blob/master/querydsl-sql/src/main/java/com/mysema/query/sql/SQLTemplates.java)
* Serialization [SQLSerializer](https://github.com/mysema/querydsl/blob/master/querydsl-sql/src/main/java/com/mysema/query/sql/SQLSerializer.java)

SQL dialect specific customizations are in subclasses of SQLTemplates